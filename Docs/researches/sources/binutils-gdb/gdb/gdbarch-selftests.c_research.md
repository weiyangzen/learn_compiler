# Research: sources/binutils-gdb/gdb/gdbarch-selftests.c

Source group: `group-000310-d94365cf43cc`
Grouped report: `Docs/researches/groups/group-000310-d94365cf43cc_research.md`

## `sources/binutils-gdb/gdb/gdbarch-selftests.c`
- Purpose: self-tests for core `gdbarch` contract assumptions, especially register conversion hooks, register naming, and stack growth semantics.
- Important symbols/configuration:
  - `register_to_value_test`: iterates builtin scalar/float/string-ish types against all cooked registers; if `gdbarch_convert_register_p` allows a pairing, it round-trips through `gdbarch_value_to_register` and `gdbarch_register_to_value`.
  - `register_name_test`: enforces `gdbarch_register_name` never returns `nullptr`, and non-empty names are unique.
  - `check_stack_growth`: validates `gdbarch_inner_than` defines exactly one direction for stack growth.
  - `INIT_GDB_FILE`: registers the tests for every architecture.
- Dependencies: selftest framework, `selftest-arch.h`, mock target context, builtin types, float formatter `target_float_from_string`, and runtime frame access via `get_current_frame`.
- Integration role: protects the generated/declared `gdbarch` API from backend regressions by asserting behavior all architecture implementations should satisfy.
- Risks: coverage is narrow relative to the size of `gdbarch`; tests only exercise combinations where `convert_register_p` returns true; mock-context/frame setup may not expose failures that appear only on real targets or unwind paths.
- Study notes: this file is useful for identifying invariants the rest of GDB assumes, especially around `register_name`, `register_to_value`, and `inner_than`.
