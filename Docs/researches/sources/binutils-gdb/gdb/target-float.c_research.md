# Research: sources/binutils-gdb/gdb/target-float.c

Source group: `group-000365-300f52de40f4`
Grouped report: `Docs/researches/groups/group-000365-300f52de40f4_research.md`

## `sources/binutils-gdb/gdb/target-float.c`

Purpose: implements typed floating-point conversion, formatting, parsing, arithmetic, comparison, and cross-format copying for target values, covering binary IEEE-like formats and decimal floating point.

Important symbols/configuration:
- Abstract strategy `target_float_ops` defines the common API for string/int/double conversion, format conversion, binary ops, and comparison.
- Binary helpers: `floatformat_totalsize_bytes`, `floatformat_precision`, `floatformat_normalize_byteorder`, `get_field`, `put_field`, `floatformat_classify`, `floatformat_mantissa`, `floatformat_printf_format`.
- `host_float_ops<T>`: fast path using host `float`/`double`/`long double` when target format matches a host format.
- `mpfr_float_ops`: precise binary-float emulation via MPFR for non-host binary formats.
- Decimal helpers and `decimal_float_ops`: use libdecnumber (`decimal32/64/128`, `decNumber`) for decimal float parsing, arithmetic, and comparison.
- Dispatcher: `get_target_float_ops_kind`, `get_target_float_ops`, then public entry points like `target_float_to_string`, `target_float_convert`, `target_float_binop`, `target_float_compare`.

Dependencies:
- GDB type system: `struct type`, `TYPE_CODE_FLT`, `TYPE_CODE_DECFLOAT`, `type_byte_order`, `floatformat_from_type`.
- Expression opcodes from `expression.h`.
- MPFR for arbitrary-precision binary emulation.
- libdecnumber DPD types for decimal float handling.
- Host float format macros `GDB_HOST_*_FORMAT`.

Integration role:
- Centralizes all value-level floating-point behavior for target data, so expression evaluation and value printing can work with target encodings rather than host-native assumptions.
- Handles mixed binary formats and decimal formats uniformly behind one API.
- Preserves target padding semantics by zeroing destination buffers before partial-width writes.

Risks:
- `target_float_convert` converts between binary and decimal categories via string round-trip, which is simple but may change formatting/rounding behavior compared with a direct numeric path.
- Host-based fallback paths necessarily depend on host floating semantics; only MPFR/decNumber paths aim at stronger fidelity.
- Decimal integer conversion is limited: `from_longest/from_ulongest` reject values outside 32-bit range because libdecnumber helper use is narrow.
- Special cases are split across dispatcher and backend classes; binary NaN/Inf printing is handled both in generic code and inside `mpfr_float_ops::to_string`.

Study notes:
- `split_half` support matters for IBM long double style formats and is explicitly handled in both binary backends.
- `target_float_same_format_p` distinguishes “same category” from “same exact layout”; only exact matches use raw `memcpy`.
- `target_float_is_valid` trusts all decimal values and defers only binary validation to `floatformat_is_valid`.
