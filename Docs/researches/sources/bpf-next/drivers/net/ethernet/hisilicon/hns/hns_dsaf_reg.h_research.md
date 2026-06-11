# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_reg.h

Source group: `group-002463-ea012a1f58c4`
Grouped report: `Docs/researches/groups/group-002463-ea012a1f58c4_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_reg.h`
This is the hardware register/bitfield catalog and MMIO helper layer for the legacy HNS DSAF/PPE/RCB/MAC blocks. Its important content is the large set of register offsets, per-field masks/shifts, global topology constants (`DSAF_*`, IRQ base indices, queue counts), and the inline helpers/macros `dsaf_{read,write}_dev`, `dsaf_set_*`, and `dsaf_get_*` that nearly all other files use. Integration-wise it is the de facto binary interface to the hardware: every driver component in this subset programs devices through these offsets and helpers. Main risks/study points: this header carries a huge amount of magic-number ABI with minimal type safety, mixes v1/v2 definitions together, and small mistakes in field masks or offsets would silently corrupt unrelated hardware state.
