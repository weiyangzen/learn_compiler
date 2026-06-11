# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_devlink.h

Source group: `group-002541-5e177e8d914e`
Grouped report: `Docs/researches/groups/group-002541-5e177e8d914e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_devlink.h`
- Minimal header defining the driver-private devlink wrapper `struct otx2_devlink` and the public register/unregister entry points.
- Important symbols: `struct otx2_devlink { struct devlink *dl; struct otx2_nic *pfvf; }`.
- Dependencies: implicit `struct devlink` and `struct otx2_nic` definitions from included users; no standalone logic.
- Integration role: keeps the core NIC object linked to devlink-owned state without embedding devlink internals into `struct otx2_nic`.
- Risks: tiny surface area; correctness depends entirely on lifetime ordering in callers.
- Study notes: this header exists mainly to break include cycles and keep devlink state opaque.
