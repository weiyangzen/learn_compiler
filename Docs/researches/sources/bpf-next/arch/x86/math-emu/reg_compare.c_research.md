# Research: sources/bpf-next/arch/x86/math-emu/reg_compare.c

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/math-emu/reg_compare.c`
Purpose: central x87 compare path for `st(0)` vs another `FPU_REG`, including ordered/unordered and EFLAGS-setting variants. Important symbols: `compare()`, `FPU_compare_st_data()`, `compare_st_st()`, `compare_i_st_st()`, `compare_u_st_st()`, `compare_ui_st_st()`, plus instruction entrypoints `fcom*`, `fucom*`, `fcomi*`, `fucomi*`; results are encoded with `COMP_*` bits from `status_w.h`. Dependencies/integration: relies on tag decoding (`FPU_gettag*`, `FPU_Special`), exception helpers, `setcc()`, `FPU_EFLAGS`, stack ops (`FPU_pop`, `poppop`), and denormal normalization via `FPU_to_exp16()`. Risks: behavior is branch-heavy around NaN/denormal/infinity edge cases, and the EFLAGS vs status-word paths must stay bit-for-bit compatible with x87/P6 semantics; note unordered compares only raise invalid on `COMP_SNaN`, not all NaNs.
