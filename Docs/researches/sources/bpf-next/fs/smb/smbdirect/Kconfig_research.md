# Research: sources/bpf-next/fs/smb/smbdirect/Kconfig

Source group: `group-003671-4cf416f4f79b`
Grouped report: `Docs/researches/groups/group-003671-4cf416f4f79b_research.md`

## `sources/bpf-next/fs/smb/smbdirect/Kconfig`
- Purpose: Kconfig entry for the reusable `smbdirect` transport support library.
- Important symbols/configuration: `config SMBDIRECT`, default `n`, depends on InfiniBand core and address translation, requires modular compatibility when `INFINIBAND` is built-in, selects `SG_POOL`.
- Dependencies: build-time only; couples SMB Direct support to RDMA subsystem availability.
- Integration role: upstream build gate for the library used by `transport_rdma.c`.
- Risks: dependency `m || INFINIBAND=y` constrains how it can be built relative to the RDMA stack.
- Study notes: separate from ksmbd’s own RDMA config gate; this controls the lower-level transport library.
