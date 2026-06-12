# Research: sources/gcc/gcc/internal-fn.def

## Purpose
`internal-fn.def` is the master catalog of GCC internal functions. It defines the universe of `IFN_*` operations that GCC can synthesize in GIMPLE without exposing them as user-callable builtins. The file is written as an X-macro list so other translation units can include it multiple times with different macro definitions to generate enums, names, flags, fnspec tables, direct-optab metadata, support predicates, and expander dispatch. The file also classifies internal functions by implementation strategy: plain hand-expanded entries, direct optab mappings, signedness-selected optab mappings, float and integer builtin-like families, conditional/vector-length wrappers, and widening families. Representative groups in this file include masked loads/stores and gather/scatter operations, arithmetic and math intrinsics, sanitizer helpers, OpenMP/OpenACC runtime shims, overflow-detecting operations, atomics, coroutine helpers, and `_BitInt` support.

## Important APIs/Data Structures
- `DEF_INTERNAL_FN`, `DEF_INTERNAL_OPTAB_FN`, `DEF_INTERNAL_SIGNED_OPTAB_FN`, `DEF_INTERNAL_FLT_FN`, `DEF_INTERNAL_INT_EXT_FN`, `DEF_INTERNAL_COND_FN`, and `DEF_INTERNAL_WIDENING_OPTAB_FN` are the core macro APIs consumed by includers. The wrappers add `ECF_LEAF` and expand into one or more concrete entries depending on category.
- Each entry carries `FLAGS` and optionally `FNSPEC`; these feed `internal_fn_flags_array` and `internal_fn_fnspec_array` in `internal-fn.cc`.
- The `TYPE` parameter on optab-based entries is not a C++ type; it is a category token that tells `internal-fn.cc` which expander and support checker family to use, such as `mask_load`, `binary`, `cond_len_ternary`, `gather_load`, or `check_ptrs`.
- Signed and widening forms encode higher-level relationships structurally. For example, `DEF_INTERNAL_WIDENING_OPTAB_FN` emits the base, `_LO`, `_HI`, `_EVEN`, and `_ODD` variants for one conceptual operation.

## Control Flow
- There is no runtime control flow in this file. Its control flow is compile-time expansion.
- Includers first define one or more `DEF_*` macros and then `#include "internal-fn.def"`.
- Depending on the includer, the same list becomes:
  - string tables and flag tables in `internal-fn.cc`
  - direct-optab metadata and optab selection switch statements in `internal-fn.cc`
  - enum values and public query helpers indirectly exposed through `internal-fn.h`
  - paired conditional or widening relationships generated from wrapper macros rather than handwritten duplicated cases
- Because wrappers synthesize multiple entries, the textual order in this file defines the final numbering and table alignment used throughout the internal-function subsystem.

## Dependencies
- The file depends on includers providing macro definitions before inclusion; otherwise the local fallback macro definitions collapse entries to simpler `DEF_INTERNAL_FN` forms.
- Semantically it depends on:
  - `ECF_*` flags from GCC call side-effect modeling
  - optab names from `optabs`/`insn-opinit`
  - expander families implemented in `internal-fn.cc`
  - `internal-fn.h` consumers that expect the generated tables and enum space to remain consistent
- Many entries assume supporting target hooks or libcall helpers exist elsewhere, such as sanitizer handlers, SIMT/OpenACC hooks, atomics, and `_BitInt` runtime functions.

## Integration Points
- `internal-fn.cc` is the main consumer. It uses the list to build `internal_fn_name_array`, `internal_fn_flags_array`, `internal_fn_fnspec_array`, `direct_internal_fn_array`, optab-selection switches, support predicates, and expander dispatch.
- `internal-fn.h` exposes helpers and metadata queries whose answers are derived from this list.
- GIMPLE producers throughout GCC can emit `IFN_*` calls only if corresponding entries exist here and the expander or lowering pipeline knows how to interpret them.
- Target-specific instruction availability feeds back into whether direct-optab entries are actually supported for particular modes.

## Risks
- This file is highly coupled to `internal-fn.cc`. Adding, removing, or reclassifying an entry without updating expander logic or support predicates can create compile-time gaps or runtime `gcc_unreachable` failures.
- Wrapper macros hide multiplicity. A single widening or conditional declaration creates several `IFN_*` values, which makes numbering, table length, and paired helper logic easy to overlook during edits.
- Misclassified `TYPE` tokens can silently route an internal function to the wrong expander/support family.
- Flags and fnspec strings affect optimization legality. Incorrect `ECF_*` or fnspec metadata can cause misoptimization rather than obvious build failures.

## Test/Build Signals
- Build-time signal is strong: many includers expand this file into switches and tables, so missing macro compatibility or malformed entries should usually fail compilation quickly.
- Weaker semantic signals remain: direct-optab support, sanitizer lowering, vector masking, and `_BitInt` entries may compile but misbehave if the catalog entry does not match `internal-fn.cc` expectations.
- The file itself contains design commentary that serves as an internal contract for how new entries must map to expanders and optabs.
