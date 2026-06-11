# Research: sources/bpf-next/arch/alpha/lib/fpreg.c

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/fpreg.c`
- Purpose: runtime helpers to read/write Alpha FP registers in full (`t`) and single (`s`) formats.
- Important symbols/config: exports `alpha_read_fp_reg`, `alpha_write_fp_reg`, `alpha_read_fp_reg_s`, `alpha_write_fp_reg_s`; uses `TS_SAVED_FP`/`TS_RESTORE_FP` to decide between live-register access and saved thread state; EV6/EV67 use integer-FP move instructions instead of memory loads/stores.
- Dependencies/integration/risk: depends on preemption being disabled around live register access; giant switch statements are repetitive but explicit, and any mismatch in saved/live format conversion would be subtle.
