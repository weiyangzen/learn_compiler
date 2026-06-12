# Research: sources/gcc/gcc/cfgloop.h

## Purpose
`cfgloop.h` is GCC's main public interface for natural-loop metadata, traversal, analysis, and transformation support. It defines the `loop` and `loops` data models, loop-state flags, iteration-bound caches, loop iterators, and the function surface used across discovery, analysis, and loop transforms.

## Important APIs/Data Structures
- Policy/decision enums:
  - `lpt_dec` and `lpt_decision` for peeling/unrolling decisions.
  - `iv_extend_code` for RTL IV modeling.
  - `loop_estimation` for cached iteration-estimate state.
  - loop-state flags such as `LOOPS_HAVE_PREHEADERS`, `LOOPS_HAVE_SIMPLE_LATCHES`, `LOOPS_HAVE_RECORDED_EXITS`, `LOOPS_NEED_FIXUP`, `LOOP_CLOSED_SSA`.
  - iteration flags `li_flags` for loop traversal order.
- Iteration-bound structures:
  - `nb_iter_bound` for per-statement upper bounds.
  - `control_iv` for non-overflow control IVs.
  - `niter_desc` and `rtx_iv` for RTL-oriented IV and trip-count analysis.
- `struct loop_exit` plus `loop_exit_hasher`: normalized representation of an edge exiting one or more loops.
- `class loop`: central per-loop state, including header/latch, child/sibling/superloop links, membership size, cached trip-count estimates, vectorization/unrolling metadata, constraint bits, exit list head, and auxiliary pass-local pointer.
- `struct loops`: per-function container holding state flags, `larray`, exit hash table, and synthetic root loop.
- Inline accessors and state helpers: `get_loop`, `loop_depth`, `loop_outer`, `loop_has_exit_edges`, `number_of_loops`, `loops_state_satisfies_p`, `loops_state_set`, `loops_state_clear`, `checking_verify_loop_structure`.
- `class loops_list`: range-based iterator utility for visiting loops in configurable orders.
- `struct target_cfgloop`: target-specific register-pressure heuristics configuration.

## Control Flow
- The header encodes the lifecycle expected by the loop subsystem:
  - Initialize/discover loops with `init_loops_structure` and `flow_loops_find`.
  - Optionally normalize shape using APIs from [`sources/gcc/gcc/cfgloopmanip.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloopmanip.h), which this header includes.
  - Query or transform loops via traversal helpers, exit queries, iteration APIs, and loop-state flags.
  - Verify consistency through `checking_verify_loop_structure`.
- State flags are the main cross-pass contract. Callers use them to declare and test whether loop preheaders, simple latches, irreducible markings, exit caches, or LC-SSA are valid.
- `loops_list` encapsulates common iteration patterns so clients can traverse loop trees without manually following `inner`/`next` pointers.

## Dependencies
- Includes [`sources/gcc/gcc/cfgloopmanip.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloopmanip.h), so manipulation flags and APIs are part of the public loop interface surface.
- References many GCC IR and CFG types (`basic_block`, `edge`, `tree`, `gimple`, `rtx_insn`, `profile_count`, `widest_int`, `sreal`, bitmaps, vectors).
- Exposes target-dependent hooks through `target_cfgloop`, connecting loop heuristics to register-allocation cost modeling.

## Integration Points
- Consumed by discovery/maintenance code in [`sources/gcc/gcc/cfgloop.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloop.cc).
- Consumed by analysis code in [`sources/gcc/gcc/cfgloopanal.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloopanal.cc).
- Consumed by transformation code in [`sources/gcc/gcc/cfgloopmanip.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloopmanip.cc) and by generic CFG wrappers in [`sources/gcc/gcc/cfghooks.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfghooks.cc).
- Acts as the contract layer between loop optimizers, vectorizers, unrollers, IV analyzers, and target-specific loop heuristics.

## Risks
- `loop` is a large mutable structure with caches, ownership links, and optimization directives. Consumers can easily invalidate invariants if they update only part of the state.
- State flags are advisory but heavily relied on. Failure to set/clear them accurately can create miscompilations rather than immediate crashes.
- The inclusion of `cfgloopmanip.h` couples query and mutation APIs; clients can accidentally depend on normalization assumptions they did not establish.
- Several fields explicitly require accessor APIs rather than direct reads (`nb_iterations`, loop state, exit caches). Bypassing those conventions risks stale or inconsistent data.

## Test/Build Signals
- Build-time signal: many inlines and templates here are instantiated widely, so signature or layout mistakes surface quickly during compilation.
- Runtime signal: `checking_verify_loop_structure` and loop-state flag checks are the expected validation path for consumers.
- Traversal helpers like `loops_list` and accessors such as `loop_depth`/`number_of_loops` are foundational; widespread pass failures after changes here would indicate interface breakage.
