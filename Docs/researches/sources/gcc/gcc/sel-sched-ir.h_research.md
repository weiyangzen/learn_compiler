# Research: sources/gcc/gcc/sel-sched-ir.h

## Purpose
This header defines the selective scheduler’s internal IR contract for GCC. It establishes the lightweight list containers, virtual-instruction representation, expression and availability-set state, fence and boundary tracking, per-insn/per-basic-block metadata, successor iteration helpers, and the public function surface that `sel-sched.cc` and related scheduler code consume.

## Important APIs/Data Structures
- `tc_t`, `deps_t`, and `state_t` integration points model target scheduler context, dependence context, and DFA pipeline state that are carried through fences.
- The shared list backend is `_list_node` / `_list_t`, with typed frontends `_xlist_t`, `ilist_t`, `av_set_t`, `blist_t`, `flist_t`, and `def_list_t`. Inline helpers such as `_list_add`, `_list_remove`, `_list_clear`, and iterator macros (`FOR_EACH_INSN`, `FOR_EACH_EXPR`, `FOR_EACH_DEF`) make these lists the fundamental container abstraction in this subsystem.
- `expr_history_def` records local transformations on an expression, including original and rewritten `vinsn_t`, speculation state, and transformation kind (`TRANS_SUBSTITUTION` or `TRANS_SPECULATION`).
- `struct _expr` is the core scheduling entity. It wraps a `vinsn_t` plus scheduler-specific state such as speculation level, usefulness, priority adjustment, origin block, original schedule cycle, transformation history, target availability, and flags like `needs_spec_check_p`, `was_substituted`, and `cant_move`.
- `struct idata_def` stores decoded instruction semantics: insn type classification, `lhs`/`rhs`, and register set/use/clobber summaries.
- `struct vinsn_def` is the virtual instruction abstraction used by the selective scheduler to share decoded instruction content across cloned or transformed instructions. Key fields are `insn_rtx`, embedded `idata_def`, hashes, reference count, cached cost, and `may_trap_p`.
- `_sel_insn_data` is the per-stream-insn record indexed by LUID. It contains the canonical `expr`, availability window level, sequence number, liveness set, dependency-analysis caches, originator bitmap, transformed-insn cache, saved dependency context, sched-group linkage, scheduling cycles, and speculation-check metadata.
- `sel_global_bb_info_def` and `sel_region_bb_info_def` split per-basic-block state into CFG-wide liveness caches and region-local note/availability caches.
- `succ_iterator` and `succs_info` define successor traversal. The iterator supports normal successors, backedges, out-of-region edges, and loop-exit skipping under outer-loop pipelining via `SUCCS_*` flags and inline helpers `_succ_iter_start`, `_succ_iter_cond`, `_eligible_successor_edge_p`, and `_succ_iter_next`.

## Control Flow
1. Scheduler users include this header to get the internal IR types, access macros, and exported entry points needed to construct and manipulate selective-scheduler state.
2. Inline list helpers provide allocation and mutation directly in the header because the typed traversal macros depend on them for efficient, low-overhead iteration across expressions, fences, boundaries, and instruction lists.
3. Instruction-level work flows through `_sel_insn_data`: macros such as `INSN_EXPR`, `INSN_VINSN`, `INSN_SEQNO`, `INSN_LIVE`, `INSN_DEPS_CONTEXT`, and `INSN_SCHED_NEXT` let the implementation treat every RTL insn as a schedulable IR node with cached analyses.
4. Basic-block traversal and code-motion decisions depend on the successor helpers. When iterating from an insn at block end, `_eligible_successor_edge_p` classifies successors as normal, back, or out-of-region, optionally skipping empty blocks and recursively collapsing inner-loop traversal to loop exits.
5. The public declarations near the end of the file expose the lifecycle implemented in `sel-sched-ir.cc`: fence initialization, context copying/reset, virtual-insn creation, expression merging/speculation, availability-set operations, dependency checks, CFG rewriting, recovery-block creation, pipelining setup/teardown, and scheduler pool management.

## Dependencies
- The header assumes GCC RTL and scheduler infrastructure types are already visible, including `rtx`, `rtx_insn`, `basic_block`, `edge`, `regset`, `bitmap`, `deps_desc`, `loop`, `object_allocator`, and GCC vector types.
- Macros such as `INSN_LUID`, `LUID_BY_UID`, `BB_TO_BLOCK`, `BLOCK_TO_BB`, `CONTAINING_RGN`, `EDGE_SUCC`, `single_succ`, and `FALLTHRU_EDGE` tie this interface tightly to Haifa scheduler and CFG internals.
- Successor-iteration helpers depend on loop analysis state such as `current_loop_nest`, `current_loops`, recorded loop exits, and the outer-loop pipelining flag.
- The file exposes many `extern` globals owned elsewhere, including `s_i_d`, `fences`, `nop_pattern`, `exit_insn`, `sel_global_bb_info`, `sel_region_bb_info`, `forced_ebb_heads`, `bbs_pipelined`, and scheduler-control flags.

## Integration Points
- `sel-sched.cc` is the primary consumer: the header explicitly labels the exported declarations as functions “used in `sel-sched.cc`”.
- `sel-sched-ir.cc` provides the implementations for nearly all declared entry points, making this header the declaration boundary between the selective-scheduler core and its IR/runtime support layer.
- Target backends integrate through target scheduler hooks surfaced indirectly by `tc_t` and the declared target-context functions.
- Dependence analysis, liveness, speculative motion, and CFG rewriting all pass through this header’s abstractions, so changes here affect selective scheduling, bookkeeping insertion, recovery block creation, and loop pipelining.

## Risks
- The API is heavily macro-driven. Type safety is weak, debugging is harder, and subtle misuse can produce silent corruption rather than localized compile-time failures.
- Ownership rules are implicit. Lists, `vinsn_t` reference counts, regsets, bitmaps, and dependency contexts all have manual lifecycle expectations that are easy to violate.
- The header mixes container internals, algorithmic helpers, global state, and exported APIs in one place, so a small change can have far-reaching ABI-like consequences inside the scheduler.
- Successor classification depends on nuanced region/topological invariants. Misunderstanding `SUCCS_NORMAL` versus `SUCCS_BACK` versus `SUCCS_OUT`, especially with outer-loop pipelining enabled, can change scheduling legality.
- Many accessors assume external initialization has already happened. Macros like `SID(INSN)` and region/block lookup helpers are unsafe if LUID or region tables are stale.

## Test/Build Signals
- This header is only active under `#ifdef INSN_SCHEDULING`, so successful builds of selective-scheduling-enabled GCC configurations are the first signal that its declarations and inline helpers remain coherent.
- The large number of inline functions and macros means compile-time breakage is likely if related GCC scheduler, loop, CFG, or RTL APIs change.
- Runtime signals would come from selective scheduling, speculative motion, bookkeeping, and outer-loop pipelining tests, because those features exercise most declared types and iterator paths.
- The explicit assertions embedded in inline helpers, especially in successor traversal and loop-exit handling, indicate that `--enable-checking` builds are important for catching violated invariants in this interface.
