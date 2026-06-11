# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/ic_pll_regs.h

Source group: `group-001008-e4efd870c6e1`
Grouped report: `Docs/researches/groups/group-001008-e4efd870c6e1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/ic_pll_regs.h`
Generated register offsets for the IC PLL block (`PLL` prototype). It exposes core divider/configuration registers (`NR`, `NF`, `OD`, `NB`, `CFG`), lock/loss/reset controls, per-output divider factor/command/select/enable/busy registers, clock gating/relaxation, and reference/frequency-monitoring registers.

The block lives in the `0x4A3100` region, which aligns with the IC PLL base information in `goya_blocks.h`. Dependencies are minimal: this is a standalone reg definition later aggregated by `goya_regs.h`. Risks: PLL programming is sequencing-sensitive, but this file provides only offsets, not safe orderings; the repeated `_0..3` divider subregisters are easy to mismatch. Study note: compare with `mc_pll_regs.h`; they appear to share the same template with only the base address changed.
