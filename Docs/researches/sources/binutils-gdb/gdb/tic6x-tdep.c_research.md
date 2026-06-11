# Research: sources/binutils-gdb/gdb/tic6x-tdep.c

Source group: `group-000394-0aa5e7ae9043`
Grouped report: `Docs/researches/groups/group-000394-0aa5e7ae9043_research.md`

## `sources/binutils-gdb/gdb/tic6x-tdep.c`
Purpose: main TI C6x architecture support: register model, prologue analysis, frame unwinding, software single-step, ABI argument/return rules, dummy calls, longjmp recovery, and `gdbarch` registration. Important symbols/config: `tic6x_unwind_cache`, `tic6x_register_names`, `arg_regs`, `tic6x_analyze_prologue`, `tic6x_skip_prologue`, `tic6x_get_next_pc`, `tic6x_software_single_step`, `tic6x_return_value`, `tic6x_push_dummy_call`, and `tic6x_gdbarch_init`; target-description features `org.gnu.gdb.tic6x.core`, `.gp`, `.c6xp` determine register layout. Dependencies: DWARF/frame infrastructure, regcache, target descriptions, language hooks, solib/Linux glue, and `tic6x-tdep.h`. Integration: this is the architecture backbone that Linux or other OSABI layers refine. Risks/study notes: much logic depends on hand-decoded instruction bit masks and ABI endianness corner cases; the dummy-call path has many special cases for structs/unions/complex values; several unexpected-size cases terminate with `gdb_assert`/`internal_error`, so the implementation is strict rather than defensive.
