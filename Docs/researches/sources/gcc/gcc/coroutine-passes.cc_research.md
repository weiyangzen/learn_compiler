# Research: sources/gcc/gcc/coroutine-passes.cc

## Purpose

`coroutine-passes.cc` implements the GCC middle-end passes that lower coroutine builtins and expand coroutine-specific internal functions into ordinary GIMPLE and CFG operations. It bridges frontend-emitted coroutine placeholders to executable control flow.

## Important APIs and Data Structures

- `lower_coro_builtin`: statement walker callback that rewrites coroutine-related builtin calls and `IFN_CO_SUSPN`.
- `execute_lower_coro_builtins`: pass body for the builtin-lowering phase.
- `pass_coroutine_lower_builtins` / `make_pass_coroutine_lower_builtins`: pass registration objects for the first lowering phase.
- `move_edge_and_update`: helper that redirects a CFG edge to a new basic block and asserts success.
- `execute_early_expand_coro_ifns`: second pass body that resolves `IFN_CO_FRAME`, `IFN_CO_YIELD`, and `IFN_CO_ACTOR`.
- `pass_coroutine_early_expand_ifns` / `make_pass_coroutine_early_expand_ifns`: registration objects for the CFG-rewriting phase.
- Data structures used in the second phase:
  - `hash_map<int_hash<HOST_WIDE_INT, -1, -2>, tree> destinations` tracks resume/destroy labels keyed by coroutine state index.
  - `auto_vec<gimple_stmt_iterator, 16> actor_worklist` defers CFG rewrites until all destination labels have been collected.

## Control Flow

The first pass walks the current function body with `walk_gimple_seq_mod`. For `IFN_CO_SUSPN`, it replaces the internal function with a direct `goto`. For library-visible builtins:

- `BUILT_IN_CORO_PROMISE` computes the promise offset from the frame pointer using two leading function-pointer slots plus alignment padding, then rewrites the call as pointer arithmetic.
- `BUILT_IN_CORO_RESUME` and `BUILT_IN_CORO_DESTROY` load function pointers from the frame header and retarget the existing call through the loaded SSA name.
- `BUILT_IN_CORO_DONE` loads the resume pointer and rewrites the builtin as a null comparison.
- Dead builtin calls with no LHS are removed when the builtin is modeled as side-effect free.

The second pass scans basic blocks for coroutine internal functions. `IFN_CO_FRAME` is replaced by the precomputed frame size expression. `IFN_CO_YIELD` records resume and destroy labels, removes the marker call, optionally removes an O0 copy, and then simplifies the following switch or condition to the "suspend now" edge. `IFN_CO_ACTOR` sites are queued while scanning. After the scan, each queued actor dispatch block is either removed if its yield site was optimized away, or has its sole outgoing edge redirected to the recorded target block. Any CFG rewrite sets `TODO_cleanup_cfg`.

Both passes are gated on `flag_coroutines`; the second also requires `f->coroutine_component`.

## Dependencies

- Includes tree/GIMPLE/SSA/CFG headers such as `gimple.h`, `gimple-iterator.h`, `gimple-walk.h`, `tree-cfg.h`, `cfghooks.h`, and `tree-into-ssa.h`.
- Depends on builtin and internal-function identities from `internal-fn.h` and the builtin tables referenced by `BUILT_IN_CORO_*`.
- Uses pass infrastructure from `tree-pass.h` and GCC context objects.
- Diagnostics depend on `diagnostic-core.h`; unsupported `alloca` usage is reported with `sorry_at`.

## Integration Points

- Consumes frontend coroutine lowering markers rather than parsing raw syntax, so it sits after frontend coroutine construction but before later optimization passes.
- The library-facing builtin lowering ties directly to the coroutine builtin definitions in `coroutine-builtins.def`.
- CFG rewrites are intentionally early enough that later inlining, DCE, and CFG cleanup can split or optimize resume and destroy paths independently.
- The pass gates and TODO flags integrate with GCC's pass manager and CFG maintenance pipeline.

## Risks

- The code assumes specific coroutine frame layout: two leading function pointers followed by an aligned promise object. ABI drift elsewhere would silently break generated coroutine support.
- `execute_early_expand_coro_ifns` assumes `IFN_CO_ACTOR` blocks have a single successor and contain a specific shape. If earlier passes change that shape, the assertions or redirections can fail.
- Yield/actor index bookkeeping is fragile; duplicate or missing indices are only partially tolerated and could misroute control flow.
- The file explicitly rejects `alloca` in coroutines, so unsupported patterns remain a user-facing limitation.

## Test/Build Signals

- There are strong structural assertions, especially around actor blocks and edge redirection, which make `checking` builds useful here.
- Diagnostic coverage should include unsupported `alloca` inside coroutines and malformed coroutine lowering scenarios.
- Functional confidence depends on coroutine execution tests that exercise promise access, `resume`, `destroy`, `done`, and multi-suspend state-machine control flow.
