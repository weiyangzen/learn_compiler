# Research: sources/gcc/gcc/tsan.cc

## Purpose
This file implements GCC's ThreadSanitizer GIMPLE instrumentation pass. Its job is to rewrite memory accesses, atomic builtins, and function entry/exit points so compiled code reports data races through the `__tsan_*` runtime interface.

## Important APIs/Data Structures
Key helpers are `get_memory_access_decl`, `is_vptr_store`, `instrument_expr`, `instrument_builtin_call`, `instrument_gimple`, `instrument_memory_accesses`, `instrument_func_entry`, `instrument_func_exit`, `replace_func_exit`, `tsan_pass`, and `tsan_finish_file`. The central static table is `tsan_atomic_table`, which maps GCC builtin IDs to ThreadSanitizer runtime builtins plus an action enum `tsan_atomic_action`.

## Control Flow
The pass starts in `tsan_pass`, initializes sanitizer builtins, walks every basic block via `instrument_memory_accesses`, and optionally injects function-entry instrumentation. Statement handling splits into two cases. For normal loads and stores, `instrument_gimple` calls `instrument_expr`, which rejects non-addressable, read-only, non-escaping, or unsupported accesses, computes an address expression, and inserts either fixed-size, range-based, or vptr-update runtime calls before or after the original statement as needed. For builtin atomics, `instrument_builtin_call` looks up the builtin in `tsan_atomic_table` and rewrites the call in place, sometimes adding extra statements to reconstruct fetch-op results or compare-exchange semantics. Function exits are either rewritten from `IFN_TSAN_FUNC_EXIT` or synthesized at return sites when entry/exit instrumentation is enabled. `tsan_finish_file` separately emits a static constructor that calls `__tsan_init`.

## Dependencies
The file depends heavily on GCC middle-end infrastructure: GIMPLE builders and iterators, CFG utilities, SSA, builtin declarations, aliasing queries, target hooks, and sanitizer support. It also uses ASan- and builtin-related headers because sanitizer builtins share common initialization paths.

## Integration Points
This pass integrates into the GIMPLE pass pipeline through `pass_tsan` and `pass_tsan_O0`, both gated by `sanitize_flags_p(SANITIZE_THREAD)` with the second pass used for non-optimized builds. It touches CFG shape, EH cleanup, SSA updates, and runtime builtin availability. Generated calls must match the libtsan ABI expected by the runtime.

## Risks
The file is semantically delicate. Missing an access causes false negatives; instrumenting a local non-escaping access causes needless overhead; mishandling call placement around throwing or synchronizing operations can change behavior. The atomic rewrite table is broad and easy to desynchronize from builtin semantics. Vptr handling and bit-field address calculation are especially error-prone because they must preserve source semantics while producing valid GIMPLE.

## Test/Build Signals
The pass exposes strong build-time signals because it relies on many builtin declarations and GIMPLE invariants. Checked builds should catch malformed CFG or SSA updates, and failures would often surface as sanitizer runtime ABI mismatches, invalid EH edges, or wrong-code under `-fsanitize=thread`. There are no local selftests in this file.
