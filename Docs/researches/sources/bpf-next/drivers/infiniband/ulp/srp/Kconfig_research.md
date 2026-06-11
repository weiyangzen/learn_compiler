# Research: sources/bpf-next/drivers/infiniband/ulp/srp/Kconfig

Source group: `group-002013-31c39138ddd3`
Grouped report: `Docs/researches/groups/group-002013-31c39138ddd3_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/srp/Kconfig`
- Purpose: Kconfig entry enabling the SRP (SCSI RDMA Protocol) driver.
- Important configuration:
  `config INFINIBAND_SRP` is `tristate`, depends on `SCSI && INFINIBAND_ADDR_TRANS`, and selects `SCSI_SRP_ATTRS`.
- Integration role:
  kernel configuration surface for building/loading SRP support.
- Risks:
  no code here; only dependency resolution and user-facing help text.
- Study notes:
  this file is orthogonal to RTRS but shows how sibling ULPs are surfaced in kernel config.
