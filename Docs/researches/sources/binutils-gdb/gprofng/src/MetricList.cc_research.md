# Research: sources/binutils-gdb/gprofng/src/MetricList.cc

Source group: `group-000470-b2184d33735e`
Grouped report: `Docs/researches/groups/group-000470-b2184d33735e_research.md`

## `sources/binutils-gdb/gprofng/src/MetricList.cc`
Builds and manages ordered metric lists for different view types (`MET_NORMAL`, `MET_CALL`, `MET_DATA`, `MET_INDX`, `MET_IO`, `MET_HEAP`, `MET_SRCDIS`). It expands `BaseMetric` registrations into visible `Metric` instances, parses textual metric specs in `parse_metric_spec()`, applies wildcard keywords (`any`, `all`, `hwc`, `bit`), updates rc-file defaults, and chooses fallback or explicit sort metrics.

Integration role is central: this is the bridge from user/config command syntax to concrete display metrics and sort state. Visible risks are subtle behavior and error-path complexity: hidden metrics are physically removed, omitted subtype prefixes are treated as static at parse time but widened later for dynamic metrics, and `parse_metric_spec()` contains an apparently stale `str += len_subtype` mutation that does nothing useful.
