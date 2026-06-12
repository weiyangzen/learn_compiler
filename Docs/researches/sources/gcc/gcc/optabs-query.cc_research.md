# Research: sources/gcc/gcc/optabs-query.cc

## Purpose
Implements target capability queries around optabs in an IR-agnostic form. It answers whether instructions or fallback mechanisms exist for conversions, extraction/insertion, vector permutes, atomics, gathers/scatters, and other low-level operations.

## Important APIs/data structures
- Core query wrappers: `convert_optab_handler(..., optimization_type)`, `direct_optab_handler(..., optimization_type)`.
- Extraction support: `extraction_insn`, `get_best_reg_extraction_insn`, `get_best_mem_extraction_insn`.
- Capability helpers: `can_extend_p`, `can_float_p`, `can_fix_p`, `can_conditionally_move_p`, `can_vec_perm_const_p`, `can_vec_perm_var_p`, `can_mult_highpart_p`, `can_compare_and_swap_p`, `can_atomic_exchange_p`, `can_atomic_load_p`, `supports_vec_gather_load_p`, `supports_vec_scatter_store_p`, `can_vec_extract`, `can_open_code_p`, `can_implement_p`.
- Global state: `default_target_optabs`, `this_fn_optabs`, and optionally `this_target_optabs`.

## Control flow
Most functions first ask direct optab/insn handlers, then fall back to synthesized strategies. Examples:
- extraction queries try legacy `insv/extv/extzv` hooks, then direct optabs, then mode widening.
- `can_fix_p` prefers `*fixtrunc` patterns, then accepts `*fix` plus separate `ftrunc`.
- vector permute queries first test direct support, then QImode lowering or target vectorizer hooks.
- atomic queries prefer `__atomic` patterns, then `__sync` patterns and finally sync libcalls where allowed.
- `supports_vec_gather_load_p` / `supports_vec_scatter_store_p` cache results in `this_fn_optabs`.
- `can_implement_p` combines inline capability from `can_open_code_p` with libfunc availability from `optab_libfunc`.

## Dependencies
- Target hooks, generated instruction tables, mode helpers, vector permute metadata, internal functions, and libfunc mapping from `optabs-libfuncs`.

## Integration points
This file is the middle-end's main decision layer before expansion: tree optimizers, vectorizers, and RTL expanders can ask "is there any viable implementation?" without caring whether it is a direct instruction, synthesized pattern, or runtime libcall.

## Risks
- Many answers are heuristic or synthesized rather than exact, especially for costs and vector-permute fallbacks.
- Cached per-function capability fields must remain coherent with target-option switching.
- The file bridges old target hooks, direct optabs, and newer internal functions; inconsistencies here can cause missed optimizations or unsupported expansions.

## Test/build signals
No local selftests. Validation comes from broad compiler bootstrap, target-specific codegen tests, atomic/vectorizer test coverage, and successful interaction with `optabs-libfuncs`.
