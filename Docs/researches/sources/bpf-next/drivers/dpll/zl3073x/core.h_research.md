# Research: sources/bpf-next/drivers/dpll/zl3073x/core.h

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/zl3073x/core.h`
Purpose: shared internal API and the main `struct zl3073x_dev` definition. Important symbols: chip flags/info, device fields for cached state arrays, DPLL list, kthread worker, devlink parameters, helper macros like `HWREG_SEQ_ITEM`, and many inline topology/frequency helpers (`zl3073x_dev_output_pin_freq_get()`, `zl3073x_dev_out_dpll_get()`, etc.). Integration/risk: this is the driver’s backbone header; study it first because most other files manipulate `zl3073x_dev` through these helpers, and the inline computations encode cross-module assumptions about synth/output/reference topology.
