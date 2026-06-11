# Research: sources/binutils-gdb/sim/ppc/e500_expression.h

Source group: `group-000636-041f828a2a80`
Grouped report: `Docs/researches/groups/group-000636-041f828a2a80_research.md`

## `sources/binutils-gdb/sim/ppc/e500_expression.h`
Macro-only helper layer for e500/SPE instruction semantics, especially register packing/unpacking and SPEFSCR/ACC manipulation. Important macros include `EV_SET_REG*`, halfword extractors, accumulator setters, bit reversal, saturating multiply/tests, and `EV_SET_SPEFSCR*` sticky/overflow update helpers. Integration assumes semantic code has `ACC`, `SPREG`, `SPEFSCR`, `MSR`, and bit constants in scope. Risks/study notes: these are side-effecting macros, not functions, so argument evaluation and local-name collisions matter; some SPU exception macros are marked “not yet used.”
