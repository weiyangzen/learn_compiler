# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mc_pll_regs.h

Source group: `group-001008-e4efd870c6e1`
Grouped report: `Docs/researches/groups/group-001008-e4efd870c6e1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mc_pll_regs.h`
Generated register offsets for the MC PLL block, same `PLL` prototype as the IC PLL. It contains the same register families: feedback/reference/output divider controls, lock/loss/reset, divider programming lanes `0..3`, clock gating, and reference threshold/frequency-calculation registers.

The base is `0x4A1100`, matching the MC PLL location from `goya_blocks.h`. Integration is through `goya_regs.h`. Risks mirror the IC PLL header: no semantic guardrails, many repeated indexed registers, and sequencing must come from driver logic or hardware docs outside this prompt. Study note: the structural identity with `ic_pll_regs.h` is a strong hint that PLL handling code can be shared per-instance.
