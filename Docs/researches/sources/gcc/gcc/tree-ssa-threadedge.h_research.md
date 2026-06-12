# Research: sources/gcc/gcc/tree-ssa-threadedge.h

## Purpose
`tree-ssa-threadedge.h` declares the forward jump-threading framework interfaces. It separates path-state management, simplification policy, and the high-level threader so different passes can reuse the same edge-threading engine with different reasoning backends.

## Important APIs and data structures
The header defines four main classes.

`jt_state` is the path-state abstraction. It exposes overridable hooks:
- `push(edge)` / `pop()` for entering and leaving edge-specific context,
- `register_equiv`, `register_equivs_edge`, and `register_equivs_stmt` for recording temporary equivalences,
- `record_ranges_from_stmt` for feeding range information,
- `get_path`, `append_path`, `dump`, and `debug` for path inspection.
Internally it stores traversed blocks in `m_blocks` separated by the `BB_MARKER` sentinel.

`jt_simplifier` is a pure virtual callback interface with one method:
- `tree simplify(gimple *, gimple *, basic_block, jt_state *)`
This is the policy hook the threader uses when direct folding is insufficient.

`hybrid_jt_state` and `hybrid_jt_simplifier` are ranger-oriented specializations. `hybrid_jt_state` intentionally suppresses statement simplification bookkeeping, while `hybrid_jt_simplifier` owns `gimple_ranger` and `path_range_query` pointers and adds a private `compute_exit_dependencies` helper.

`jump_threader` is the public high-level engine. Its public API is:
- constructor/destructor,
- `thread_outgoing_edges(basic_block)`,
- `remove_jump_threads_including(edge_def *)`,
- `thread_through_all_blocks(bool may_peel_loop_headers)`.

The header also exports `propagate_threaded_block_debug_into`, `single_succ_to_potentially_threadable_block`, and the global SSA-value table interface `ssa_name_values` / `SSA_NAME_VALUE` / `set_ssa_name_value`.

## Control flow
The header itself contains little executable logic, but it defines the control-flow architecture:
1. A caller creates a `jump_threader` with a chosen `jt_simplifier` and `jt_state`.
2. The caller asks it to inspect outgoing edges from basic blocks.
3. The threader consults state/simplifier hooks while constructing candidate paths.
4. The caller later asks it to realize all registered paths with `thread_through_all_blocks`.

Within that structure, `jt_state` is responsible for path context lifetime, and `jt_simplifier` is responsible for proving statements/conditions reducible under that context.

## Dependencies
The header depends on GCC internal types such as `edge`, `basic_block`, `gimple`, `tree`, and `vec`. It is also coupled to ranger types through forward references in `hybrid_jt_simplifier`, and to the thread-update layer through the threader's use of `fwd_jt_path_registry` in the implementation.

The `SSA_NAME_VALUE` macro creates an intentional dependency on a global `vec<tree>` store shared with the implementation. Comments in the header note that this arrangement is legacy and ideally would live inside the class.

## Integration points
This header is the main seam between pass-specific logic and the reusable forward threader:
- Passes can subclass `jt_state` to track richer equivalence or range state.
- Passes can subclass `jt_simplifier` to inject custom folding.
- Users that want ranger-backed simplification can use `hybrid_jt_simplifier` directly.
- Any pass using the threader can later cancel queued paths with `remove_jump_threads_including`.

The debug helpers and global SSA-value accessor also make the header part of the diagnostics and simplification surface, not just object construction.

## Risks
The biggest design risk is the mixed ownership model. `jump_threader` uses caller-supplied simplifier/state objects, but the global `ssa_name_values` table is shared legacy state rather than object-local state. That makes reentrancy and future refactoring harder.

Another risk is interface looseness: most `jt_state` hooks are no-ops by default, so a caller can accidentally instantiate a state object that compiles but provides much weaker reasoning than intended. The framework relies on the caller understanding which overrides matter for their pass.

Because the header only forward-declares several dependencies, mismatched lifetime assumptions for ranger/path-query objects would also surface only at integration time.

## Test/build signals
Build-time signal is straightforward: any source including this header must already have the GCC internal types in scope. Link-time correctness depends on the implementations in `tree-ssa-threadedge.cc` matching every declared virtual and exported symbol.

Runtime signal is stronger at the interface level:
- `jt_state::dump/debug` provide inspection hooks.
- `SSA_NAME_VALUE` and `set_ssa_name_value` let tests observe temporary simplification state.
- Successful path discovery followed by `thread_through_all_blocks` is the end-to-end proof that the header/implementation contract is intact.
