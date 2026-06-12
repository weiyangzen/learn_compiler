# Research: sources/gcc/gcc/analyzer/kf-lang-cp.cc

## Purpose
Implements C++-specific known-function semantics for allocation, deallocation, and exception-runtime helpers.

## Important APIs/Data Structures
- Free helper `is_placement_new_p`: distinguishes placement new from allocating new by signature.
- Known-function handlers: `kf_operator_new`, `kf_operator_delete`, `kf_cxa_allocate_exception`, `kf_cxa_begin_catch`, `kf_cxa_end_catch`, `kf_cxa_call_unexpected`.
- `throw_of_unexpected_type`: pending diagnostic for exception-specification violations.
- `register_known_functions_lang_cp`: registers all C++ handlers.

## Control Flow
- `kf_operator_new` checks pointer-size signatures, optionally validates placement-new target bounds, then either returns the placement buffer or creates a heap region; post-call it can assert non-null results when exceptions imply failure by throwing.
- `kf_operator_delete` poisons deleted heap regions on return.
- Exception helpers allocate exception storage, move exception state between thrown/caught stacks, or warn and terminate when `__cxa_call_unexpected` indicates an unexpected exception type.

## Dependencies
- `analyzer/common.h`, `diagnostic.h`, `region-model.h`, `call-details.h`.
- Uses analyzer exception-state support embedded in `region_model`.

## Integration Points
- Registered from `kf.cc` as language-specific extensions.
- Cooperates with the region model's heap-region creation, exception stacks, and constraints.
- Diagnostics from `throw_of_unexpected_type` plug into the standard analyzer emission pipeline.

## Risks
- Placement-new detection intentionally gives up on method-type overloads, which may miss user-defined overload semantics.
- Non-null postcondition logic depends on GCC exception flags and `TREE_NOTHROW`.
- `operator delete` simply poisons the region reached by the pointer; aliasing and custom allocators remain outside this model.

## Test/Build Signals
- Analyzer-only file with explicit warning option `OPT_Wanalyzer_throw_of_unexpected_type`.
- Registration-focused structure suggests targeted regression tests per known function and exception helper.
