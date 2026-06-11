# Research: sources/bpf-next/drivers/block/rnbd/Kconfig

Source group: `group-001067-01978c2285fa`
Grouped report: `Docs/researches/groups/group-001067-01978c2285fa_research.md`

## `sources/bpf-next/drivers/block/rnbd/Kconfig`
- Purpose: Kconfig definitions for the RDMA Network Block Device client/server components.
- Important symbols/configuration: `BLK_DEV_RNBD` is a hidden bool selected by either side. `BLK_DEV_RNBD_CLIENT` depends on `INFINIBAND_RTRS_CLIENT` and selects `SG_POOL`. `BLK_DEV_RNBD_SERVER` depends on `INFINIBAND_RTRS_SERVER`.
- Integration role: establishes build-time feature gates for RNBD over RTRS/RDMA; client and server can be built independently as modules or built-ins.
- Risks: the hidden umbrella symbol means other code may key off `CONFIG_BLK_DEV_RNBD` even when only one side is enabled. No defaults are provided, so enablement is entirely dependency- and config-driven.
- Study notes: the help text makes clear this driver sits on RTRS rather than generic TCP/NBD plumbing.
