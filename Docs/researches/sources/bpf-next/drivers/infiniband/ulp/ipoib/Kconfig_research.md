# Research: sources/bpf-next/drivers/infiniband/ulp/ipoib/Kconfig

Source group: `group-002010-9cd0e45cd8ea`
Grouped report: `Docs/researches/groups/group-002010-9cd0e45cd8ea_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/Kconfig`
- Purpose: Kconfig definitions for the IP-over-InfiniBand ULP.
- Important symbols/configuration: `INFINIBAND_IPOIB` enables the driver; `INFINIBAND_IPOIB_CM` enables connected mode; `INFINIBAND_IPOIB_DEBUG` and `INFINIBAND_IPOIB_DEBUG_DATA` compile in debug paths and debugfs exposure.
- Dependencies/integration: depends on `NETDEVICES && INET`; `INFINIBAND_IPOIB_CM` depends on the base option; data-path debug depends on debug support.
- Risks: help text explicitly calls out connected-mode multicast/UD packet-drop caveats and performance impact for data-path debug builds.
- Study notes: this is configuration only, but it explains user-visible operational modes and which optional object files the `ipoib` Makefile may add.
