# Research: sources/bpf-next/drivers/infiniband/ulp/rtrs/Kconfig

Source group: `group-002012-97872f553aae`
Grouped report: `Docs/researches/groups/group-002012-97872f553aae_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/Kconfig`
- Purpose: configuration entries for the RTRS RDMA transport core plus client/server modules.
- Important symbols/configuration: `CONFIG_INFINIBAND_RTRS` is an internal tristate dependency hub; `CONFIG_INFINIBAND_RTRS_CLIENT` and `CONFIG_INFINIBAND_RTRS_SERVER` each depend on `INFINIBAND_ADDR_TRANS` and `select INFINIBAND_RTRS`.
- Integration role and notes: help text positions RTRS as a reliable RDMA transport base layer with multipathing, separate from iSCSI/iSER. The split indicates shared core plus role-specific modules.
