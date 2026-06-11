# Research: sources/binutils-gdb/sim/ppc/double.c

Source group: `group-000636-041f828a2a80`
Grouped report: `Docs/researches/groups/group-000636-041f828a2a80_research.md`

## `sources/binutils-gdb/sim/ppc/double.c`
Thin configuration wrapper that instantiates the generic software FP engine in `dp-bit.c` for double-precision use with explicit integer typedefs and `US_SOFTWARE_GOFAST` naming. It defines `SFtype/DFtype` and integer aliases, then includes `dp-bit.c` directly. Integration role is build-time specialization rather than independent logic. Study notes: because implementation is header-included C, symbol set depends entirely on preprocessor state.
