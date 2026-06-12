# Research: sources/gcc/gcc/omp-selectors.h

## Purpose
`omp-selectors.h` defines the data model for OpenMP context selectors in a form that can be shared by GCC's C-family/OpenMP middle end and the Fortran parser without dragging in `tree` dependencies. It standardizes selector-set codes, selector codes, property kinds, and lookup-table metadata used to parse and validate `declare variant` / trait-selector syntax.

## Important APIs/Data Structures
- `enum omp_tss_code`: trait set selector codes such as `OMP_TRAIT_SET_CONSTRUCT`, `OMP_TRAIT_SET_DEVICE`, `OMP_TRAIT_SET_IMPLEMENTATION`, and `OMP_TRAIT_SET_USER`.
- `enum omp_ts_code`: trait selector codes including device traits (`DEVICE_KIND`, `DEVICE_ISA`, `DEVICE_ARCH`, `DEVICE_NUM`), implementation traits, user conditions, and construct traits (`TARGET`, `TEAMS`, `PARALLEL`, `FOR`, `SIMD`, `DISPATCH`).
- `enum omp_tp_type`: property-shape classifier covering identifiers, name lists, device-number expressions, boolean expressions, clause lists, and implementation extensions.
- `struct omp_ts_info`:
  - `name`
  - `tss_mask`
  - `tp_type`
  - `allow_score`
  - `valid_properties`
  This table drives selector validation and context restrictions.
- Lookup tables and helpers:
  - `extern const char *omp_tss_map[]`
  - `extern struct omp_ts_info omp_ts_map[]`
  - `omp_lookup_tss_code`
  - `omp_lookup_ts_code`

## Control Flow
- The header itself does not execute logic.
- Intended flow in consumers:
  - parse textual selector-set and selector names;
  - convert them to enum codes with `omp_lookup_tss_code` and `omp_lookup_ts_code`;
  - validate property shape and allowed property names using `omp_ts_map`.
- `valid_properties == null` is explicitly documented as a control-flow escape hatch meaning validation must occur in custom code rather than table-driven logic.

## Dependencies
- Deliberately lightweight and independent from GCC `tree` nodes.
- Depends only on standard C/C++ enum/struct declarations and companion implementation tables elsewhere in the GCC source base.

## Integration Points
- Shared between OpenMP parsing and semantic analysis components, especially where Fortran needs the same selector vocabulary as the middle end.
- Supports OpenMP context-selector features such as `declare variant` matching by providing a canonical enum/table layer rather than ad hoc string comparisons.
- The separation from `omp-general.h` is itself an integration choice: parser code can include selector metadata without inheriting middle-end IR dependencies.

## Risks
- Selector support is table-driven, so omissions or stale masks in `omp_ts_map` can produce silent acceptance/rejection mismatches across languages.
- Because this file centralizes enum values shared by multiple consumers, reordering entries or changing sentinel values would be high-risk ABI-like churn inside GCC.
- Some validation is intentionally non-table-driven when `valid_properties` is null, which increases the chance of divergent behavior between callers.

## Test/Build Signals
- Build signal: standalone include guard `GCC_OMP_SELECTORS_H`.
- Structural signal: the explicit `*_LAST` and `*_INVALID = -1` sentinels support bounds checks and parser error handling in consumers.
- Integration signal: successful compilation of both parser-side and middle-end selector users confirms the header remains tree-independent as intended.
- There are no tests or assertions inside the header; correctness depends on selector parsing, trait matching, and table-driven validation paths elsewhere in GCC.
