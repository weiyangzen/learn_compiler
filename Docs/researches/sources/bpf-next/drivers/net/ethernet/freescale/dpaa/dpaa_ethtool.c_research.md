# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa/dpaa_ethtool.c

Source group: `group-002449-d47895d9322a`
Grouped report: `Docs/researches/groups/group-002449-d47895d9322a_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa/dpaa_ethtool.c`
Purpose: ethtool operations for DPAA, including phylink passthrough, driver stats export, hashing controls, timestamp info, portal interrupt coalescing, pause config, and MAC-level counters. Important symbols: stats string tables, `dpaa_get_ethtool_stats()`, `dpaa_get_rxfh_fields()` / `dpaa_set_rxfh_fields()`, `dpaa_get_ts_info()`, and coalescing accessors using QMan portal APIs. Dependencies/integration: consumes `dpaa_priv`, per-CPU stats, `mac_device` callbacks, phylink helpers, QMan portal knobs, and PTP QorIQ device lookup from DT. Risks: stats layout is partly custom and partly raw struct memcpy, so ABI depends on struct field order/size; coalescing changes are applied across affine portals with manual rollback on failure. Study notes: the driver exposes both software datapath stats and hardware MAC/queue-manager observability, and uses `keygen_in_use` to reflect hardware RX hash enablement.
