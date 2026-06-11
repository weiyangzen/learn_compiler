# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc_pll_regs.h

Source group: `group-001012-28ad89a43956`
Grouped report: `Docs/researches/groups/group-001012-28ad89a43956_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc_pll_regs.h`
Auto-generated PLL register map for the shared `TPC_PLL` block, covering divider parameters (`NR/NF/OD/NB`), config/reset/lock handling, divider programming and busy flags, clock gating/relaxation, and frequency-calculation thresholds. This header integrates outside the per-TPC execution path, in clocking and stability management for TPC-related logic. Risks/study notes: clock-control registers are high impact and underspecified here; field semantics must come from surrounding driver code or hardware docs.
