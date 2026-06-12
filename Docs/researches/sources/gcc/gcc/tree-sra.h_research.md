# Research: sources/gcc/gcc/tree-sra.h

## Purpose
`tree-sra.h` is the small public interface for GCC's tree SRA implementation. It exposes the type-screening and total-scalarization helper routines that other compilation code can call without depending on the large implementation file.

## Important APIs and data structures
- `bool type_internals_preclude_sra_p (tree type, const char **msg);`
  - Reports whether a type contains internal layout properties that make SRA unsafe, and returns a textual reason.
- `unsigned HOST_WIDE_INT sra_get_max_scalarization_size (void);`
  - Exposes the current function's size limit for total scalarization.
- `bool sra_total_scalarization_would_copy_same_data_p (tree t1, tree t2);`
  - Compares two types from a "copied bits/padding" perspective for total scalarization decisions.
- `inline bool is_va_list_type (tree type)`
  - Treats `TYPE_MAIN_VARIANT (type) == TYPE_MAIN_VARIANT (va_list_type_node)` as the canonical `va_list` test used by early SRA.

No new structs or classes are defined here; this header is declaration-only.

## Control flow
- There is no standalone control flow in this header beyond the inline `is_va_list_type` predicate.
- Callers use the header as a decision surface before or around SRA:
  - Type suitability queries go through `type_internals_preclude_sra_p`.
  - Scalarization-size policy queries go through `sra_get_max_scalarization_size`.
  - Padding/bit-copy compatibility checks go through `sra_total_scalarization_would_copy_same_data_p`.
  - Early-pass filtering of `va_list` uses `is_va_list_type`.

## Dependencies
- Relies on GCC core tree types being available before inclusion, especially `tree`, `HOST_WIDE_INT`, `TYPE_MAIN_VARIANT`, and `va_list_type_node`.
- The semantics of all three non-inline declarations are implemented in `tree-sra.cc`.

## Integration points
- Provides the minimal coupling point between `tree-sra.cc` and other middle-end code that needs SRA-related policy decisions.
- `is_va_list_type` exists specifically to coordinate early SRA / IPA-SRA behavior around preserving `va_list` objects.

## Risks
- Because the header exposes only declarations, callers must preserve the implementation's intended semantics; treating these helpers as cheap shape predicates instead of layout-sensitive policy checks would be misleading.
- `is_va_list_type` depends on `TYPE_MAIN_VARIANT`, so any caller expecting qualifiers or typedef wrappers to matter would be wrong.
- The size-limit API is function- and option-sensitive in implementation; callers should not cache it globally.

## Test/build signals
- Build signal is primarily linkage: any mismatch between this header and `tree-sra.cc` would fail compilation or linking.
- The inline `is_va_list_type` has no dedicated local assertions here; confidence comes from consistent use across early-SRA codepaths in the implementation file.
- Since behavior lives elsewhere, practical validation comes from pass-level tests that exercise candidate rejection, size limits, and total scalarization compatibility.
