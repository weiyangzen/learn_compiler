# Research: sources/bpf-next/drivers/clk/hisilicon/clk-hisi-phase.c

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/hisilicon/clk-hisi-phase.c`
Purpose: implements a generic HiSilicon phase-adjustable clock backed by a register field whose encoded values map to explicit degrees. Important symbols are `struct clk_hisi_phase`, `hisi_phase_regval_to_degrees()`, `hisi_phase_degrees_to_regval()`, and exported `clk_register_hisi_phase()`.
Dependencies/integration: sits under the common clock framework and is called by `hisi_clk_register_phase()` in `clk.c`. Callers supply per-clock phase tables, register offsets, width/shift, and lock.
Risks/study notes: only exact degree values listed in `phase_degrees[]` are supported; unsupported inputs return `-EINVAL`. Register access is fully generic, so bad mask/shift/table data from callers will silently misprogram hardware.
