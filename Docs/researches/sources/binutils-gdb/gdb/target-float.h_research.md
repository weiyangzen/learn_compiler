# Research: sources/binutils-gdb/gdb/target-float.h

Source group: `group-000365-300f52de40f4`
Grouped report: `Docs/researches/groups/group-000365-300f52de40f4_research.md`

## `sources/binutils-gdb/gdb/target-float.h`

Purpose: declares the public typed target-floating-point API used elsewhere in GDB.

Important symbols/configuration:
- Validation/zero tests: `target_float_is_valid`, `target_float_is_zero`.
- String conversion: `target_float_to_string`, `target_float_from_string`.
- Integer/double conversion: `target_float_to_longest`, `target_float_from_longest`, `target_float_from_ulongest`, `target_float_to_host_double`, `target_float_from_host_double`.
- Format conversion and arithmetic: `target_float_convert`, `target_float_binop`, `target_float_compare`.

Dependencies:
- `expression.h` for `enum exp_opcode`.
- GDB scalar types like `gdb_byte`, `LONGEST`, `ULONGEST`, and `struct type`.

Integration role:
- Thin stable interface hiding the multiple float backends in `target-float.c`.

Risks:
- Header alone does not signal category restrictions; implementation asserts that binary and decimal types are not mixed in one compare/binop.

Study notes:
- Default argument on `target_float_to_string` exposes the “canonical formatting” path used for special binary values and full-precision output.
