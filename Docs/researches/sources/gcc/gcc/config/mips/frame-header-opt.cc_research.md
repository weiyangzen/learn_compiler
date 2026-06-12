# Research: sources/gcc/gcc/config/mips/frame-header-opt.cc

## Purpose
This file implements an IPA optimization that reduces caller-allocated frame-header usage for old-ABI MIPS targets when callees do not require that stack area.

## Important APIs/Data Structures
- Pass metadata: `pass_data_ipa_frame_header_opt`.
- Pass class: `pass_ipa_frame_header_opt`.
- Registration entry point: `mips_register_frame_header_opt()`.
- Analysis helpers: `is_leaf_function`, `has_inlined_assembly`, `needs_frame_header_p`, `callees_functions_use_frame_header`, `set_callers_may_not_allocate_frame`.
- Main pass body: `frame_header_opt()`.
- Uses per-function machine flags `does_not_use_frame_header`, `optimize_call_stack`, and `callers_may_not_allocate_frame`.

## Control Flow
The pass gates on `TARGET_OLDABI`, `flag_frame_header_optimization`, and `optimize > 0`. It then makes three passes over all defined functions: mark functions that do not use frame headers themselves, mark callers whose callees do not require frame headers and that are not leaf functions, and finally propagate `callers_may_not_allocate_frame` to called functions of optimized callers.

## Dependencies
- Depends on GCC IPA/pass infrastructure, CFG/basic-block traversal, GIMPLE call and asm inspection, and cgraph iteration.
- Assumes MIPS machine-function data carries the optimization flags it mutates.

## Integration Points
- Registered after the `comdats` pass.
- Influences later prologue/epilogue generation through machine flags consulted by the MIPS backend.

## Risks
- The optimization is intentionally conservative when CFGs are missing, calls are indirect, functions are weak, or inline asm is present.
- Because it mutates machine-function flags based on whole-program inspection, stale assumptions in later codegen could cause stack-layout bugs.
- Old-ABI-only applicability narrows testing exposure relative to mainstream new-ABI paths.

## Test/Build Signals
Signals include IPA pass registration/build success, code-generation tests for old-ABI prologues and argument-save areas, and regressions around leaf/non-leaf and indirect-call cases.
