# Research: sources/bpf-next/arch/parisc/math-emu/dbl_float.h

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/math-emu/dbl_float.h`
- Purpose: core macro library for double-precision representation and arithmetic in the emulator. It abstracts field access, normalization, shifts, comparisons, NaN/Inf tests, rounding helpers, overflow/underflow handling, and extended-precision temporary arithmetic.
- Important symbols/deps: `Dbl_*` accessors/mutators, `Twoword_add/subtract`, `Dbl_right_align`, `Dbl_denormalize`, `Dbl_setoverflow`, `Dblext_*` four-word helpers, and dependence on underlying low-level macros like `Deposit_*`, `Shiftdouble`, `Variable_shift_double`, `Rounding_mode()`. Risk/study notes: this header effectively defines the emulator’s arithmetic DSL; many macros mutate arguments and rely on strict calling patterns, so local reasoning requires expanding macros carefully.
