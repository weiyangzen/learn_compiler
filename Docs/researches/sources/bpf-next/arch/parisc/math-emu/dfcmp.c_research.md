# Research: sources/bpf-next/arch/parisc/math-emu/dfcmp.c

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/math-emu/dfcmp.c`
- Purpose: double-precision compare that sets the condition bit result according to PA-RISC condition encoding, including ordered/unordered NaN behavior.
- Important symbols/deps: `dbl_fcmp`, `Exception(cond)`, `Unordered(cond)`, `Equal/Lessthan/Greaterthan(cond)`, NaN signaling tests, and status updates through `Set_status_cbit`. Risk/study notes: comparison splits on sign, zero, and NaN cases explicitly; correctness depends on the external condition-code macros, not on returning a rich compare enum.
