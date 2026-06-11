# Research: sources/bpf-next/drivers/infiniband/ulp/srpt/Kconfig

Source group: `group-002014-5923a5dc67d6`
Grouped report: `Docs/researches/groups/group-002014-5923a5dc67d6_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/srpt/Kconfig`
Purpose: build-time switch for SRP target support.

Important symbols and configuration:
- `CONFIG_INFINIBAND_SRPT` is a `tristate`.
- Depends on `INFINIBAND`, `INFINIBAND_ADDR_TRANS`, and `TARGET_CORE`.

Dependencies:
- Requires the RDMA stack plus the Linux target core/LIO subsystem.

Integration role:
- Gates compilation of the SRP target driver module/object.
- The help text positions SRPT as target-side SRP over RDMA.

Risks:
- No extra selects here; integrators must satisfy target-core and InfiniBand address translation dependencies explicitly.

Study notes:
- This file is the top-level enable bit for `ib_srpt.o`; runtime behavior is mostly configured later through configfs and module params.
