# Research: sources/binutils-gdb/libiberty/floatformat.c

Source group: `group-000523-b11275cd02fa`
Grouped report: `Docs/researches/groups/group-000523-b11275cd02fa_research.md`

## `sources/binutils-gdb/libiberty/floatformat.c`
- Purpose: bidirectional conversion and validation for many target floating-point encodings used by GDB/binutils.
- Important symbols/configuration: a large set of `const struct floatformat` descriptors for IEEE, VAX, i387 extended, ARM extended, IA64 spill, IBM long double, and bfloat16. Core helpers are `get_field`, `put_field`, `mant_bits_set`, `floatformat_to_double`, `floatformat_from_double`, and `floatformat_is_valid`; some formats provide custom validators such as `floatformat_i387_ext_is_valid` and `floatformat_ibm_long_double_is_valid`.
- Dependencies/integration: depends on `floatformat.h` descriptor definitions and math functions like `ldexp`/`frexp`. This is ABI/binary-tooling-critical because it interprets raw target-memory encodings.
- Risks/study notes: many conversions intentionally collapse rich NaN distinctions into host `NAN`; split formats only partially model full precision. Bit numbering is in big-endian bit order regardless of byte order, so `get_field`/`put_field` are the key study points.
