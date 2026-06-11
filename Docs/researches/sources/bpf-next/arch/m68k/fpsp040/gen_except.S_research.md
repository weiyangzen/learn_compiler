# Research: sources/bpf-next/arch/m68k/fpsp040/gen_except.S

Source group: `group-000755-c3af2beb39ce`
Grouped report: `Docs/researches/groups/group-000755-c3af2beb39ce_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/gen_except.S`
- Purpose: converts FPSP-computed status in `USER_FPSR` plus enable bits in `USER_FPCR` into a restorable hardware exception frame, choosing whether to report E1/E3/busy/unimp exceptions or suppress them.
- Important symbols: `gen_except`, `exc_tbl`, `commonE1`, `commonE3`, `ovfl_unfl`, `do_clean`, `finish_up`, `bug1384`.
- Dependencies: uses `fpsp.h` frame sizes/offsets, external exit points `real_trace`, `fpsp_done`, `fpsp_fmt_error`, and assumes emulation routines have already populated `FP_SCR1`, `RES_FLG`, `UFLG_TMP`, `CU_ONLY`, and `USER_FPSR`.
- Integration role: final bridge from software emulation back to architected 68040 exception delivery. It grows/shrinks fsave frames, synthesizes `CMDREG3B`, and preserves visible exception ordering.
- Risks: frame-format branching is brittle and hardware-version dependent; busy/unimp conversion and the `bug1384` workaround are subtle, and incorrect `E1/E3/UFLAG` transitions could report the wrong exception on return.
- Study notes: exception priority is encoded via `bfffo` over the enabled-exception byte; this file is the best place to understand how software status becomes a real trap.
