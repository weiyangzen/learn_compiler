# Research: sources/gcc/gcc/cfgexpand.cc

## Purpose

`cfgexpand.cc` implements GCC's `expand` pass, which lowers a function from GIMPLE SSA plus CFG form into RTL plus an RTL CFG. It owns three tightly coupled responsibilities: mapping SSA partitions and declarations onto RTL locations, planning and allocating stack storage for locals and temporaries, and walking each basic block to emit RTL for statements, control flow, debug info, exception edges, and function prologue/epilogue support.

## Important APIs/Data Structures

- `gimple_assign_rhs_to_tree(gimple *stmt)`: reconstructs a tree expression from a `GIMPLE_ASSIGN` RHS, preserving statement location metadata when needed. This is used in normal expansion and in debug-value recovery paths.
- `estimated_stack_frame_size(struct cgraph_node *node)`: computes a fast approximation of local stack usage without running the full packing algorithm. The comment makes clear this is intended for inline heuristics rather than exact layout.
- `expand_remove_edge(edge e)`: expansion-safe wrapper around `remove_edge`; if expansion is already in RTL mode but the destination block still has GIMPLE PHIs, it removes PHI arguments first.
- `set_parm_rtl(tree parm, rtx x)`: binds a `PARM_DECL` or `RESULT_DECL` and its default SSA definition to the RTL selected during parameter/result setup.
- Global state:
  - `struct ssaexpand SA`: the central out-of-SSA expansion state shared with rewrite/finish helpers.
  - `gimple *currently_expanding_gimple_stmt`: current statement context for profile-aware builtin expansion.
  - `stack_vars`, `decl_to_stack_part`, `stack_vars_sorted`, `frame_phase`, `has_protected_decls`, `has_short_buffer`: state for deferred stack-slot packing.
- Stack layout helpers:
  - `class stack_var`: per-variable or per-partition record containing `decl`, `size`, `alignb`, representative chain links, and conflict bitmap.
  - `class stack_vars_data`: auxiliary AddressSanitizer/HWASan data used while materializing packed stack slots.
  - `align_local_variable`, `alloc_stack_frame_space`, `align_frame_offset`, `add_stack_var`, `add_stack_var_conflict`, `expand_stack_vars`, `account_stack_vars`.
- Expansion helpers:
  - `expand_one_ssa_partition`, `expand_one_stack_var`, `expand_one_register_var`, `expand_one_error_var`, `expand_one_var`.
  - `expand_used_vars_for_block`, `clear_tree_used`, `init_vars_expansion`, `fini_vars_expansion`.
  - CFG and block lowering helpers such as `expand_split_edge`, `maybe_cleanup_end_of_block`, `expand_gimple_cond`, and `expand_gimple_basic_block`.
- Pass registration:
  - `pass_data_expand` declares required GIMPLE/SSA/CFG properties and that the pass provides `PROP_rtl`.
  - `class pass_expand` and `make_pass_expand` register the pass with the RTL pass manager.

## Control Flow

The top-level entry point is `pass_expand::execute(function *fun)`.

1. It rewrites out of SSA via `rewrite_out_of_ssa(&SA)` and allocates `SA.partition_to_pseudo`.
2. It prepares debug handling, discovers arrays that must be forced to the stack, resets global expansion state, and marks the compiler as actively expanding to RTL.
3. It expands recorded local variables by calling `expand_used_vars`, which recursively visits lexical blocks, decides whether each object becomes a pseudo, an immediate stack slot, or a deferred packed stack slot, and emits pre-function RTL sequences for variable setup.
4. It calls `expand_function_start`, wires up parameter/result RTL, and then propagates each SSA partition's RTL assignment back to all SSA names and related declarations.
5. It emits special function-level constructs such as `__main` for `main`, stack protector prologue code, and PHI-node expansion.
6. It converts each GIMPLE basic block to RTL by iterating from the synthetic init block through the CFG with `expand_gimple_basic_block`. During this phase it creates labels, emits statement RTL, repairs edges, strips tree-only edge flags, and records head/end insns for blocks not yet fully converted.
7. It finalizes debug locations, tears down tree CFG/SSA state, constructs RTL entry/exit structure, commits pending edge insertions, purges dead or abnormal edges, and finishes EH generation and stack alignment.
8. It performs post-expand cleanup such as tail-call fixups, profile propagation, CFG cleanup, initial-value setup, RTL unsharing, and final bookkeeping on nested functions and output flags.

Within variable expansion, the key control-flow split is between immediate allocation and deferred packing:

- `defer_stack_allocation` decides whether a variable should be postponed into the quadratic conflict-based packing phase. Reasons include stack protector, ASan, very large alignment, optimization level, or large ignored-scope variables.
- Deferred objects are accumulated in `stack_vars`, conflicts are discovered by walks over statement operands and protection-phase rules, partitions can be coalesced, and `expand_stack_vars` assigns final offsets.
- Immediate objects are expanded directly through `expand_one_stack_var_1` or assigned pseudos/hard registers through `expand_one_ssa_partition` and `expand_one_register_var`.

Debug control flow is also notable. When TER-expanded SSA names would otherwise produce misleading later debug uses, the block expander synthesizes debug temporaries at the last real use and rewrites future debug binds to refer to those temporaries instead of reconstructing stale RHS trees.

## Dependencies

The file depends on a broad slice of GCC middle-end and backend interfaces:

- Tree/GIMPLE/SSA infrastructure: `tree.h`, `gimple.h`, `ssa.h`, `tree-cfg.h`, `tree-dfa.h`, `tree-ssa.h`, `tree-outof-ssa.h`, `gimple-iterator.h`, `gimple-expr.h`, `gimple-walk.h`, `gimple-range.h`.
- RTL and backend emission: `rtl.h`, `emit-rtl.h`, `recog.h`, `optabs.h`, `regs.h`, `expr.h`, `explow.h`, `calls.h`, `output.h`, `rtl-iter.h`.
- CFG maintenance across both IRs: `cfghooks.h`, `cfgrtl.h`, `cfganal.h`, `cfgbuild.h`, `cfgcleanup.h`, `cfgloop.h`.
- Diagnostics, debug, and metadata: `diagnostic.h`, `debug.h`, `gimple-pretty-print.h`, `print-tree.h`, `attribs.h`.
- Sanitizers and security features: `asan.h`, hardware memory tagging hooks via `targetm.memtag`, stack protector logic, patchable function entry attributes.
- IPA/call graph context: `cgraph.h`, especially for `estimated_stack_frame_size`.

This dependency profile reflects that `cfgexpand.cc` is a boundary layer between high-level GIMPLE optimization state and low-level target-aware RTL generation.

## Integration Points

- Pass pipeline integration: `make_pass_expand` exposes the pass, while `pass_data_expand` defines the required/destroyed IR properties. Other passes rely on expansion as the point where `PROP_ssa` and `PROP_gimple` disappear and `PROP_rtl` becomes available.
- Out-of-SSA integration: `rewrite_out_of_ssa`, `expand_phi_nodes`, and `finish_out_of_ssa` cooperate through `SA`.
- Parameter/result setup: `set_parm_rtl` is used during `expand_function_start`-related setup to ensure declarations and default defs share the same RTL.
- Inline heuristics and IPA: `estimated_stack_frame_size` provides size estimates to call graph decisions before full expansion.
- CFG manipulation during lowering: `expand_remove_edge` and `expand_split_edge` protect correctness while some blocks are already RTL and others still contain GIMPLE PHIs.
- Sanitizer/runtime integration: ASan/HWASan-specific stack layout and tagging hooks alter slot placement and may synthesize base registers and poisoning metadata. Stack protector classification influences partition conflicts and guard allocation.
- Debug info integration: location propagation in `gimple_assign_rhs_to_tree`, TER debug rewriting, emitted `VAR_LOCATION` notes, and post-pass debug location expansion all feed debug backends.

## Risks

- Global mutable state: `SA`, `currently_expanding_gimple_stmt`, stack-packing tables, and block-label maps make the pass stateful and order-sensitive. Refactors must preserve initialization/finalization order.
- Mixed-IR CFG transitions: helpers like `expand_remove_edge` exist because blocks can straddle GIMPLE and RTL during lowering. Incorrect edge handling can leave PHIs inconsistent or violate CFG verifier expectations.
- Stack-slot packing complexity: conflict discovery and deferred allocation trade compile-time cost against frame compactness. The code explicitly avoids full packing in `estimated_stack_frame_size` because the full problem is quadratic.
- Alignment and sanitizer interactions: stack layout is influenced by `FRAME_GROWS_DOWNWARD`, preferred stack boundary, ASan red zones, HWASan granules, and target-supported maximum alignment. Small changes can silently break ABI assumptions or sanitizer correctness.
- Debug fidelity hazards: TER reconstruction can create stale or aliased expressions unless the special debug-temporary path is preserved.
- Special cases around parameters/results: `set_parm_rtl` and the post-expansion cleanup depend on default-def partition membership and exact RTL identity checks; mismatches can corrupt debug attributes or argument handling.

## Test/Build Signals

- The file is assertion-heavy: `gcc_assert`, `gcc_checking_assert`, and `gcc_unreachable` are used throughout stack allocation, partition mapping, CFG cleanup, and parameter/result synchronization. Checking builds should detect many invariants early.
- `pass_data_expand` provides a strong build-time signal for pass scheduling correctness by declaring required and destroyed properties.
- The code emits user-visible warnings for stack protector coverage gaps and malformed patchable-function-entry attributes, so compiler tests can validate these paths with diagnostics.
- `dump_file` support emits a "Full RTL generated for this function" marker, which is a useful signal for RTL dump-based tests.
- The function calls `checking_verify_flow_info()` after CFG cleanup, indicating that successful verifier execution is a key postcondition of the pass.
