# Research: sources/gcc/fixincludes/tests/base/bits/floatn.h

## Purpose
This fixture captures a cluster of glibc C++ compatibility fixes for `_FloatN` and `_FloatNx` support. It verifies that older GCC C++ modes use stricter gating than plain C before exposing literal suffixes, typedefs, and `_Complex` aliases.

## Important APIs/Data Structures
- Guard macros under test:
  `GLIBC_CXX_FLOATN_1_CHECK`
  `GLIBC_CXX_FLOATN_2_CHECK`
  `GLIBC_CXX_FLOATN_3_CHECK`
  `GLIBC_CXX_FLOATN_4_CHECK`
  `GLIBC_CXX_FLOATN_5_CHECK`
- Key policy condition repeated throughout:
  `defined __cplusplus && !__GNUC_PREREQ (13, 0)`
- Important transformed items:
  `__f128`, `__f64`, `_Float16`, `_Float128`, `__CFLOAT128`, `__CFLOAT64`

## Control Flow
1. Each check macro gates one family of related transformations.
2. Within each family, preprocessor conditions distinguish older GCC support from newer support.
3. The core rewrite changes generic `defined __cplusplus` gating into a more precise “C++ and GCC older than 13” condition.
4. Some sections also preserve internal nesting on long-double or powerpc-specific branches.

## Dependencies
- Derived from `inclhack.def` rules `glibc_cxx_floatn_1` through `glibc_cxx_floatn_5`.
- Depends on glibc header conventions, GCC predefined macros, and target floating-point macros such as `__LDBL_MANT_DIG__`.

## Integration Points
- This is one of the richer regression fixtures because it reflects several related rules applied to one header family.
- It represents modern glibc/GCC interoperability policy encoded in `inclhack.def`.

## Risks
- The rules are version-sensitive and therefore prone to staleness as GCC evolves.
- Because the fixture spans several separate fixes, ordering and overlap matter.
- `_FloatN` support varies by language mode and architecture, so unintended over- or under-matching is a real risk.

## Test/Build Signals
- The five `GLIBC_CXX_FLOATN_*` check macros provide granular regression coverage.
- The repeated `!__GNUC_PREREQ (13, 0)` refinement is the key expected-output signature.
- Generated preamble confirms this is expected transformed output, not a shipped glibc header.
