# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hnae.h

Source group: `group-002462-3934f08f2e6c`
Grouped report: `Docs/researches/groups/group-002462-3934f08f2e6c_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hnae.h`
- Purpose: framework ABI/header for descriptors, rings, queues, handles, AE ops, and inline buffer helpers.
- Important symbols/config: `struct hnae_desc` is the packed HW descriptor format; `struct hnae_ae_ops` is the large driver-facing vtable; `RINGF_DIR`, `ring_dist()`, `ring_space()`, and `hnae_*buffer*()` helpers define ring semantics and buffer attach/detach flow.
- Dependencies/integration: pulled in by both the generic framework and DSAF-specific implementation; ties queue/ring code to Linux DMA, PHY, ethtool, and netdev types.
- Risks/study notes: many constants/macros are hardware-layout critical. `assert()` disappears outside `DEBUG`, so runtime validation is limited. `qs[]` is a flexible array owned by AE implementations, and ring logic assumes one permanently unused slot to distinguish full vs empty.
