# Research: sources/binutils-gdb/gas/flonum.h

Source group: `group-000210-a907ddc3f2ae`
Grouped report: `Docs/researches/groups/group-000210-a907ddc3f2ae_research.md`

## `sources/binutils-gdb/gas/flonum.h`
Purpose: public interface for GAS arbitrary-precision floating-point handling, representing values as `mantissa * 2^exponent` using `LITTLENUM_TYPE` chunks from `bignum.h`.

Important symbols/configuration: `FLONUM_STRUCT` stores `low/high/leader` digit pointers, base-`LITTLENUM_RADIX` `exponent`, and a `sign` field overloaded for normal sign plus NaN/Inf/QNaN/SNaN encodings. Exposes `flonum_positive_powers_of_ten[]`, `flonum_negative_powers_of_ten[]`, `table_size_of_flonum_powers_of_ten`, `atof_generic`, `flonum_copy`, `flonum_multip`, and `ERROR_EXPONENT_OVERFLOW`.

Dependencies/integration: depends on `bignum.h`; used by decimal-to-internal float parsing and arbitrary-precision arithmetic in the assembler.

Risks: `sign` is semantically overloaded beyond `'+'`/`'-'`; callers must honor the `leader==low-1` zero convention and pointer lifetime/ownership rules not expressed here.

Study notes: the power-of-ten tables are sparse-by-exponent (`10^(2^n)`) to avoid huge lookup tables for large decimal exponents.
