# Research: sources/binutils-gdb/gas/config/atof-vax.c

Source group: `group-000172-95d15f8bb667`
Grouped report: `Docs/researches/groups/group-000172-95d15f8bb667_research.md`

## `sources/binutils-gdb/gas/config/atof-vax.c`
Purpose: VAX-specific floating-literal encoder that converts GAS `FLONUM_TYPE` values into VAX `f/d/g/h` floating formats.

Important symbols/configuration:
- `atof_vax_sizeof` maps format letters to final byte sizes.
- `what_kind_of_float` resolves format letter to `(precision, exponent_bits)`.
- `atof_vax` allocates a temporary flonum buffer, calls `atof_generic`, then `flonum_gen2vax`.
- `flonum_gen2vax` is the main encoder: zero handling, sign validation, exponent rebiasing, mantissa packing, and one-bit rounding.
- `vax_md_atof` is the assembler entrypoint, consuming `input_line_pointer` and emitting chars with `md_number_to_chars`.

Dependencies:
- GAS interfaces from `as.h`: `input_line_pointer`, `atof_generic`, `md_number_to_chars`, `know`.
- Shared `FLONUM_TYPE`/`LITTLENUM_TYPE` representation and assembler expression parsing conventions.

Integration role:
- Parallel to `atof-ieee.c`, but specialized for VAX ABI layouts and reserved-operand invalid encoding. It is the target-local `md_atof` helper for VAX assemblers.

Risks:
- No NaN/Inf support beyond rejecting non-`+`/`-` signs and emitting reserved-operand code `0x8000`.
- Also uses static bit-reader globals, so it is not reentrant.
- Overflow detection is simpler than the IEEE path and may be easy to misread because it preserves `return_value` even after generating invalid output.

Study notes:
- VAX layout still uses the same “sign/exponent/high-fraction in first word” packing model, which is why much of the algorithm resembles the IEEE backend.
- `MAX_PRECISION` is larger here because `h` format is 16 bytes / 8 littlenums.
