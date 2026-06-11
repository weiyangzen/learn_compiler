# Research: sources/bpf-next/arch/x86/math-emu/control_w.h

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/control_w.h`
- Purpose: Defines x87 control-word bit masks, rounding modes, precision modes, and `FULL_PRECISION`.
- Important symbols: `CW_RC`, `CW_PC`, exception-mask bits, `RC_*`, `PR_*`, `FULL_PRECISION`.
- Dependencies/integration: Included broadly across emulator arithmetic, exception, and transcendental code.
- Risks/study notes: Visible macro naming is inconsistent: the file defines `_Const_` but several exception-mask macros use `Const_`. That mismatch is worth checking in the full tree because it would be preprocessor-significant.
