# Grafana dashboard for pgbackrest_exporter

A dashboard of metrics produced by [pgbackrest_exporter](https://github.com/woblerr/pgbackrest_exporter).

To get this dashboard from **grafana.com**: [pgBackRest Exporter Dashboard](https://grafana.com/grafana/dashboards/17709-pgbackrest-exporter-dashboard/).

To get this dashboard from **github.com**: [pgBackRest Exporter Dashboard](https://github.com/woblerr/pgbackrest_exporter-dashboard).

![image 1](https://grafana.com/api/dashboards/17709/images/15041/image)
![image 2](https://grafana.com/api/dashboards/17709/images/15042/image)
![image 3](https://grafana.com/api/dashboards/17709/images/15043/image)

The dashboard assumes that each stanza name identifies a single backup set
within the selected Prometheus data source. If multiple exporters report
different backup sets under the same stanza name, the dashboard may combine
their metrics. Adjust the filters and grouping labels to distinguish these
backup sets in your environment.

## Compatibility with pgBackRest exporter versions

Depending on the version of the pgbackrest_exporter, it is recommended to use different versions of the dashboard.

| Dashboard version | pgbackrest_exporter version |
|---|---|
| `rev9` | `>= v0.24.0` |
| `rev8` | `>= v0.23.0` `< v0.24.0` |
| `rev7` | `>= v0.22.0` `< v0.23.0` |
| `rev6` | `>= v0.20.0` `< v0.22.0` |
| `rev3` | `>= v0.16.0` `< v0.20.0` |
| `rev2` | `< v0.16.0` |
