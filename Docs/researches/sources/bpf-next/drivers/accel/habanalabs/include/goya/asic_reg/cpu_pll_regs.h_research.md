# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/cpu_pll_regs.h

Source group: `group-001007-e7fbd4886a09`
Grouped report: `Docs/researches/groups/group-001007-e7fbd4886a09_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/cpu_pll_regs.h`
- Purpose: auto-generated MMIO address map for the Goya CPU PLL block.
- Important symbols: PLL numerator/feedback/divider registers (`NR`, `NF`, `OD`, `NB`), config/reset, lock and loss handling, divider factor/select/enable/busy sets, clock gating/relaxation, and frequency-calculation/reference-monitoring registers.
- Integration role: used by clock-management code to program CPU PLL frequency and validate lock/reference health.
- Dependencies: this file only supplies addresses; field masks are expected elsewhere.
- Risks: PLL programming is sequencing-sensitive, but this header captures none of that policy; writes to divider or reset registers without following hardware rules can destabilize clocks.
- Study notes: separate `DIV_FACTOR_*`, `DIV_SEL_*`, and `DIV_EN_*` banks imply multiple downstream clock outputs or domains hanging off the CPU PLL.
