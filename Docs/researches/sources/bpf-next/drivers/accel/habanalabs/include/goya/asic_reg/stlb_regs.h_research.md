# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/stlb_regs.h

Source group: `group-001010-e0392abb0b4a`
Grouped report: `Docs/researches/groups/group-001010-e0392abb0b4a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/stlb_regs.h`
- Auto-generated MMIO offsets for the `STLB` block.
- Important layout is compact: invalidation request/base registers at `0x490010`-`0x490018`, feature and AXI cache config through `0x49002C`, link-list control and invalidate-all/state registers through `0x490048`, and `SRAM_INIT` at `0x49004C`.
- Dependency/integration: meant to be consumed with `stlb_masks.h`. The small register count suggests this block is configured through a few high-leverage knobs rather than extensive tables. Study notes: the close one-to-one pairing with the mask header makes this an easy block to reverse-map.
