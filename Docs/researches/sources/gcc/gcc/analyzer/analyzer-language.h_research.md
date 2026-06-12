# Research: sources/gcc/gcc/analyzer/analyzer-language.h

## Purpose
This header defines the frontend-facing contract for handing translation-unit information to the analyzer. It abstracts frontend lookup of constants, types, and globals so the analyzer can remain frontend-agnostic.

## Important APIs/Data Structures
- `class translation_unit`: abstract interface with:
  - `lookup_constant_by_id(tree id) const`
  - `lookup_type_by_id(tree id) const`
  - `lookup_global_var_by_id(tree id) const`
- `on_finish_translation_unit(const translation_unit &tu)`: analyzer hook invoked after TU completion.

## Control Flow
- The header itself contains no executable control flow.
- Frontends are expected to implement `translation_unit` lookups and call `on_finish_translation_unit` after parsing/semantic processing completes.

## Dependencies
- Includes `analyzer/analyzer-logging.h` for analyzer-side logging compatibility.
- Uses GCC `tree` nodes as the shared identifier/type/value currency.
- The declarations are present only when `ENABLE_ANALYZER` is set.

## Integration Points
- Frontend code implements `translation_unit` for its own representation of visible declarations/macros/enums.
- `analyzer-language.cc` consumes this interface to cache constants and notify analyzer event channels.
- Future analyzer subsystems can use `lookup_type_by_id` and `lookup_global_var_by_id` even though this file set only shows constant stashing today.

## Risks
- The interface is intentionally narrow; if analyzer models need richer frontend metadata, the abstraction will need extension.
- `tree`-based APIs couple callers to GCC internal node conventions and validity rules.
- Missing or imprecise frontend implementations will reduce analyzer fidelity without compile-time enforcement beyond virtual dispatch.

## Test/Build Signals
- Hidden behind `#if ENABLE_ANALYZER`, so non-analyzer builds do not expose the API.
- The public hook is easy to exercise indirectly by enabling `-fanalyzer` and inspecting logged or published TU-finished behavior.
