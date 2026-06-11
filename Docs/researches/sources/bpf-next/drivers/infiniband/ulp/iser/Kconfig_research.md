# Research: sources/bpf-next/drivers/infiniband/ulp/iser/Kconfig

Source group: `group-002011-bfe2c88514bb`
Grouped report: `Docs/researches/groups/group-002011-bfe2c88514bb_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/iser/Kconfig`
- Purpose: Kconfig entry for the iSER upper-layer protocol driver.
- Important symbols/configuration: `CONFIG_INFINIBAND_ISER` is tristate, depends on `SCSI && INET && INFINIBAND_ADDR_TRANS`, and selects `SCSI_ISCSI_ATTRS`.
- Integration role: controls whether the iSER module/object is built and exposed in kernel configuration menus as “iSCSI Extensions for RDMA (iSER)”.
- Risks/study notes: this file is purely build/config metadata; the only visible ABI implication here is dependency gating and module presence.
