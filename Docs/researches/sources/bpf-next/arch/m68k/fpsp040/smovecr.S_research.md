# Research: sources/bpf-next/arch/m68k/fpsp040/smovecr.S

Source group: `group-000755-c3af2beb39ce`
Grouped report: `Docs/researches/groups/group-000755-c3af2beb39ce_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/smovecr.S`
- Purpose: emulates `fmovecr`, returning architected constants rounded to user precision/mode.
- Important symbols: `smovcr`, mode/precision constant tables imported from `get_op.S` (`PIRN`, `SMAL*`, `BIG*`), local `FZERO`, paths `PI_TBL`, `SM_TBL`, `BG_TBL`, `set_finx`.
- Dependencies: external `round` and the exported constant tables; uses `USER_FPCR`, `USER_FPSR`, and scratch `FP_SCR1`.
- Integration role: special entry from `do_func` because `fmovecr` does not use the normal unimplemented-opcode format. It translates the immediate offset into a constant, sets inexact when required, then optionally rounds to single/double.
- Risks: offset decoding is sparse and many ranges intentionally map to zero; correctness depends on the table contents in `get_op.S` matching rounding-mode expectations.
- Study notes: unlike most files, this is mostly lookup-plus-rounding logic; it is a compact example of how FPSP separates architectural constant selection from shared rounding machinery.
