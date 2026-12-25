# Odoo ERP Audit Add-on for Splunk

**Download:** [TA-odoo_audit_for_splunk-1.0.0.tgz](https://github.com/zmour/TA-odoo_audit_for_splunk/releases/latest)

Odoo logins, changes tracked on records, and server errors, read with the external API. Mapped to the CIM.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Works with: Splunk Cloud Platform, Splunk Enterprise 9.x and 10.x, Splunk Enterprise Security
- CIM data models: Alerts, Authentication, Change

## Data collected

| Input | Source type | CIM |
|---|---|---|
| Logins | `odoo:login` | Authentication |
| Changes on records | `odoo:change` | Change |
| Server log | `odoo:server` | Alerts |

## Install

1. Install the add-on on the search heads. On Splunk Enterprise with a distributed setup, install it on the heavy forwarder that runs the inputs and on the indexers too.
2. Splunk Cloud: install it from the app browser, inputs run on the search head (Victoria Experience) or on the IDM (Classic Experience).

## Get access to the source

1. Create a dedicated user with the group Administration / Settings, or with read access to the models that you collect.
2. In its preferences, Account Security, create an API key. The external API needs the plan Custom on odoo.com.
3. The server log exists only when Odoo runs with the option log_db. The text of the messages is never collected.
4. The add-on uses JSON-RPC, that Odoo has announced to replace in a future version.

## Configure

1. Open the add-on, then **Configuration > Account > Add**. Secrets are encrypted by Splunk.
2. If your Splunk server goes through a proxy, fill in **Configuration > Proxy**. Every call of the add-on uses it.
3. Open **Inputs > Create New Input**, choose the account, the index and the interval.

## Check

```
sourcetype IN ("odoo:login", "odoo:change", "odoo:server") | stats count by sourcetype, event_class
```

Logs of the add-on: `index=_internal source=*ta-odoo_audit_for_splunk*`. Set the level to DEBUG in **Configuration > Logging** for details.

## How the collection works

- The position is kept in the KV store: a restart neither loses nor repeats events.
- HTTP 429 and 5xx answers are retried up to 5 times, with the delay asked by the service (Retry-After).
- If a poll fails half-way, the next one fills the gap. Delivery is at least once.
- Only https is allowed, and redirects are refused so that a credential never reaches another host.

## Third-party software

requests, urllib3, certifi, idna, charset-normalizer, PySocks, solnlib, splunktaucclib, splunk-sdk, defusedxml, sortedcontainers. Their licenses are in the `lib` folder.

Odoo is a trademark of its owner. This add-on is not affiliated with or endorsed by Odoo.

## License

Apache-2.0. Bundled libraries keep their own license.
