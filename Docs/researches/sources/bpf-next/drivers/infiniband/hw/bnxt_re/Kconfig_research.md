# Research: sources/bpf-next/drivers/infiniband/hw/bnxt_re/Kconfig

Source group: `group-001972-23625f2ab376`
Grouped report: `Docs/researches/groups/group-001972-23625f2ab376_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/Kconfig`
- Purpose: build-time enablement for the legacy/current `bnxt_re` Broadcom RoCE driver.
- Important configuration: `CONFIG_INFINIBAND_BNXT_RE` is `tristate`, depends on `64BIT`, `INET`, `DCB`, and `BNXT`, and builds module `bnxt_re`.
- Dependencies: hard-couples RDMA support to the Broadcom Ethernet stack (`BNXT`) and to networking/DCB support.
- Integration role: gates the entire `drivers/infiniband/hw/bnxt_re` subtree in kernel configuration.
- Risks: the `64BIT` dependency is absolute here; 32-bit kernels cannot build this driver from this Kconfig alone.
- Study notes: the help text still names “NetXtreme-E 10/25/40/50 gigabit RoCE HCAs”, which frames the supported hardware generation for this subtree.
