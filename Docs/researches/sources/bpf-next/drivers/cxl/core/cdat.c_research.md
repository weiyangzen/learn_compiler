# Research: sources/bpf-next/drivers/cxl/core/cdat.c

Source group: `group-001252-41a727f607c9`
Grouped report: `Docs/researches/groups/group-001252-41a727f607c9_research.md`

## `sources/bpf-next/drivers/cxl/core/cdat.c`
Parses CDAT performance tables and folds them into endpoint partition QoS/performance data and region bandwidth/latency calculations. Important building blocks are `cdat_dsmas_handler()`, `cdat_dslbis_handler()`, `cdat_sslbis_handler()`, `cxl_endpoint_parse_cdat()`, `cxl_switch_parse_cdat()`, and the bottom-up aggregation logic in `cxl_region_shared_upstream_bandwidth_update()` that combines PCI link data, endpoint DSLBIS, and switch SSLBIS. Study notes: latency is accumulated along a path while bandwidth uses `min` per hop and `sum` across parallel paths; visible risks are the many early-abort cases for asymmetric/non-PCI topologies and the fact that missing/partial CDAT data silently leaves performance state unset.
