# Research: sources/bpf-next/arch/parisc/math-emu/dfdiv.c

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/math-emu/dfdiv.c`
- Purpose: double-precision division using a non-restoring divide algorithm after operand normalization and special-case handling.
- Important symbols/deps: `dbl_fdiv`, `Twoword_subtract`, `Twoword_add`, mantissa normalization macros, `guardbit/stickybit/inexact`, `Dbl_denormalize`, and flag/trap helpers. Risk/study notes: division loop is arithmetic-heavy and sensitive to off-by-one normalization/guard-bit handling; underflow logic duplicates the “tiny after rounding” check pattern seen elsewhere.
