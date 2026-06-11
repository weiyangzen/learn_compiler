# Research: sources/binutils-gdb/gas/config/atof-ieee.c

Source group: `group-000172-95d15f8bb667`
Grouped report: `Docs/researches/groups/group-000172-95d15f8bb667_research.md`

## `sources/binutils-gdb/gas/config/atof-ieee.c`
Purpose: generic GAS floating-literal backend that parses a decimal/string floating constant into target-emittable IEEE-style `LITTLENUM_TYPE` words, including half/single/double/extended/pseudo-extended forms.

Important symbols/configuration:
- Precision constants `H/B/F/D/X/P_PRECISION` and optional `X_PRECISION_PAD`/`P_PRECISION_PAD` define word counts and emission padding.
- `atof_ieee_detail` builds a temporary `FLONUM_TYPE` using the global `generic_floating_point_number`, calls `atof_generic`, then lowers via `gen_to_words`.
- `atof_ieee` maps format letters (`h/b/f/d/x/p`, plus aliases) to `(precision, exponent_bits)`.
- `gen_to_words` is the core encoder: handles zero, NaN, infinities, denormals, exponent overflow, explicit-integer-bit extended formats, and rounding.
- `ieee_md_atof` is the target-facing helper: consumes `input_line_pointer`, serializes words through `md_number_to_chars`, and applies end-word ordering plus padding.

Dependencies:
- GAS globals/APIs from `as.h`: `input_line_pointer`, `atof_generic`, `as_bad`, `as_warn`, `gas_assert`, `md_number_to_chars`.
- Character helpers from `safe-ctype.h`.
- Target hooks/macros alter ABI details: `TC_M68K`, `TC_I386`, `TC_LARGEST_EXPONENT_IS_NORMAL`, `FLT_CHARS`, `EXP_CHARS`.

Integration role:
- Shared implementation for many `tc-*.c` targets through `ieee_md_atof`; it centralizes float parsing while leaving target endianness/format admission to callers and preprocessor hooks.

Risks:
- Heavy reliance on mutable global state (`generic_floating_point_number` and static bit-reader globals) makes it non-reentrant.
- Encoding behavior varies materially by target macros, especially extended precision and NaN handling.
- Overflow/invalid cases intentionally emit sentinel bit patterns rather than halting assembly, so downstream behavior depends on diagnostics being noticed.
- Rounding/denormal paths are intricate and architecture-specific; they are the highest-regression area.

Study notes:
- The file operates on 16-bit “littlenums”, not bytes; byte order is deferred to callers.
- `next_bits`/`unget_bits` form a small bitstream reader over the normalized flonum mantissa.
- `P` format is treated here even though it is “not strictly IEEE”; target code is expected to filter unsupported types.
