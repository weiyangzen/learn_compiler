# Research: sources/binutils-gdb/sim/d10v/endian.c

Source group: `group-000609-88c53c13d903`
Grouped report: `Docs/researches/groups/group-000609-88c53c13d903_research.md`

## `sources/binutils-gdb/sim/d10v/endian.c`
Purpose: Small endian helper implementation for D10V raw memory/register encoding.

Important symbols/configuration: `get_word`, `get_longword`, `get_longlong`, `write_word`, `write_longword`, and `write_longlong` implement big-endian byte packing/unpacking over byte arrays. `ENDIAN_INLINE` lets the same source be included inline from `d10v-sim.h` or compiled standalone as `endian.o`.

Dependencies: Includes `defs.h`, `sim-main.h` when standalone, and `d10v-sim.h`.

Integration role: All D10V memory/register transfers in `interp.c` and `simops.c` depend on these helpers via macros like `READ_16`, `WRITE_16`, `RW`, and `SLW`.

Risks: Behavior is simple but architecture-specific; callers must already guarantee valid bounds/alignment. The dual inline/compiled inclusion model is convenient but easy to misread if debugging symbol origin.

Study notes: This file is mechanically straightforward; the key takeaway is that D10V simulator state is serialized in big-endian target byte order.
