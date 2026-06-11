# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/cn20k.h

Source group: `group-002540-55ac46bf2368`
Grouped report: `Docs/researches/groups/group-002540-55ac46bf2368_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/cn20k.h`
- Purpose: public CN20K NIC header for silicon-specific init, mailbox IRQ, and TC MCAM management.
- Important symbols: prototypes for `cn20k_init()`, PFVF mailbox IRQ registration/control, and TC helper entry points for add/delete/alloc/free.
- Dependencies: `otx2_common.h` plus forward declarations of `struct otx2_flow_config` and `struct otx2_tc_flow`.
- Integration role: keeps CN20K-specific hooks visible to the generic NIC driver without exposing implementation detail.
- Risks: minimal; this is an interface header only.
- Study notes: the TC helpers are the main functional delta surfaced here, reflecting CN20K-specific MCAM layout constraints.
