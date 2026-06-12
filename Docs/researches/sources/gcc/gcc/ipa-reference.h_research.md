# Research: sources/gcc/gcc/ipa-reference.h

## Purpose
This header exposes the public query and lifecycle hooks for GCC’s IPA static-reference analysis. It lets other passes ask which compilation-unit statics a function may read or write, finalize the pass-global state, and map trees to the bitmap UID space used by the analysis.

## Important APIs/Data Structures
- `bitmap ipa_reference_get_read_global (cgraph_node *fn)`: returns the static-variable bitmap describing what `fn` may read, or a sentinel/`NULL` when analysis data is unavailable.
- `bitmap ipa_reference_get_written_global (cgraph_node *fn)`: same contract for writes.
- `void ipa_reference_cc_finalize (void)`: resets persistent state so the compiler process can be reused safely.
- `int ipa_reference_var_uid (tree t)`: maps a variable declaration to the bit position used in the reference bitmaps.
- The API intentionally exposes `bitmap` and `tree` directly rather than wrapping them in a higher-level object.

## Control Flow
The header itself contains no executable logic, but it defines the consumer workflow:
1. The IPA reference pass populates internal summaries in `ipa-reference.cc`.
2. Later optimization code queries read/write bitmaps through the two getter functions.
3. Consumers can translate a variable `tree` to the bitmap domain with `ipa_reference_var_uid()`.
4. Compiler shutdown or same-process reruns call `ipa_reference_cc_finalize()` to release state.

## Dependencies
- Depends on GCC core types that define `bitmap`, `tree`, and `cgraph_node`.
- The actual storage, pass registration, LTO serialization, and sentinel bitmap semantics all live in `ipa-reference.cc`.

## Integration Points
- This is the narrow interface layer between `ipa-reference.cc` and the rest of the middle end.
- Passes that want precise static-clobber information consume these getters instead of reaching into summary objects directly.
- The finalize hook is meant for `toplev::finalize`, which makes this header part of the compiler lifecycle contract, not just an optimization API.

## Risks
- The API returns raw bitmaps with sentinel values such as “all statics” or “no statics”; callers must already understand those conventions.
- `NULL` can mean “no data available”, which is semantically different from “no reads” or “no writes”.
- Because only declarations are present here, consumers must stay aligned with the implementation’s availability checks and LTO semantics.

## Test/Build Signals
- The small surface area suggests the main validation is integration coverage: if the pass or its clients change incompatibly, many IPA consumers would fail to build or miscompile.
- Exposing `ipa_reference_cc_finalize()` is a strong signal that same-process compiler reruns are an expected supported path.
- The presence of both query and UID APIs indicates downstream code relies on both whole-function summaries and per-variable bitmap interpretation.
