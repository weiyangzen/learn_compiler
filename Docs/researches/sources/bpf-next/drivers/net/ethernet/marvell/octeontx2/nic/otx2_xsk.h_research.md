# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_xsk.h

Source group: `group-002542-0d28d597c304`
Grouped report: `Docs/researches/groups/group-002542-0d28d597c304_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_xsk.h`
- Purpose: minimal AF_XDP/XSK interface declarations for the OTX2 driver.
- Important symbols: pool setup/enable/disable, wakeup, RX buffer allocation, zero-copy NAPI submission, and SQ attachment APIs.
- Dependencies: forward declarations for `otx2_nic`, `xsk_buff_pool`, `net_device`, and TX queue structs.
- Integration role: lets common datapath and queue setup code call XSK support without depending on the implementation file.
- Risks: none in isolation; all semantics live in `otx2_xsk.c`.
- Study notes: use as the public surface for AF_XDP support in this driver subset.
