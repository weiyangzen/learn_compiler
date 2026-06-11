# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/psoc_cpu_pll_regs.h

Source group: `group-000995-1223cdf212cc`
Grouped report: `Docs/researches/groups/group-000995-1223cdf212cc_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/psoc_cpu_pll_regs.h`
Auto-generated register address header for the `PSOC_CPU_PLL` block. Key symbols expose PLL parameter programming (`NR`, `NF`, `OD`, `NB`, `CFG`), lock/reset state (`LOSE_MASK`, `LOCK_INTR`, `LOCK_BYPASS`, `DATA_CHNG`, `RST`), divider programming and command paths (`DIV_FACTOR_*`, `DIV_FACTOR_CMD_*`, `DIV_SEL_*`, `DIV_EN_*`, `DIV_FACTOR_BUSY_*`), clock gating/relaxation (`CLK_GATER`, `CLK_RLX_*`), and reference/frequency-monitoring registers (`REF_*`, `PLL_NOT_STABLE`, `FREQ_CALC_EN`, `RLX_BITMAP_*`). It depends on surrounding PLL-control code to supply bit definitions and required sequencing. Integration role is low-level clock-tree bring-up / tuning for the PSOC CPU domain. Risks/study notes: divider programming is almost certainly sequence-sensitive, `BUSY` registers matter for safe updates, and multiple parallel divider slots suggest per-output clock handling.
