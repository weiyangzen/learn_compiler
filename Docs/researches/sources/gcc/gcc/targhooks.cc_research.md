# Research: sources/gcc/gcc/targhooks.cc

## Purpose
`targhooks.cc` implements GCC's machine-independent fallback behavior for target hooks. It lets the middle end migrate from old target macros to typed hook callbacks while keeping functional defaults for backends that have not specialized a given behavior.

## Important APIs/data structures
- Early hooks such as `default_legitimate_address_p`, `default_legitimize_address`, `default_promote_function_mode*`, `default_return_in_memory`, and `default_setup_incoming_varargs` cover core ABI and addressing decisions.
- Mid-file groups handle vectorization and cost modeling (`default_builtin_vectorized_function`, `default_autovectorize_vector_modes`, `default_vectorize_related_mode`, `default_vectorize_create_costs`), register allocation (`default_secondary_reload`, `default_preferred_reload_class`, `default_class_max_nregs`), and address spaces (`default_addr_space_*`, `target_default_pointer_address_modes_p`).
- Later sections implement library/cost/policy defaults such as `default_libc_has_function`, `default_memory_move_cost`, `default_use_by_pieces_infrastructure_p`, `default_pch_valid_p`, `default_optab_supported_p`, `default_bitint_type_info`, and `default_memtag_*`.
- The file uses shared structures from across GCC: `secondary_reload_info`, `function_arg_info`, `HARD_REG_SET`, `poly_int64`, `vec_info`, `ao_ref`, and target-wide globals like `targetm`, `word_mode`, and `global_options_set`.

## Control flow
Control flow is mostly simple per-hook decision logic. Many defaults return fixed answers, defer to legacy macros, or forward to other generic routines such as `memory_address_p`, `promote_mode`, `have_insn_for`, `optab_handler`, or `can_duplicate_and_interleave_p`. A few functions perform multi-step policy checks: `default_secondary_reload` analyzes reload forms, `default_target_can_inline_p` compares target option state, `default_get_pch_validity` snapshots option fields for later compatibility checks, and `default_use_by_pieces_infrastructure_p` estimates whether by-pieces expansion is profitable.

## Dependencies
The implementation pulls in a large portion of GCC internals: RTL, trees, alias analysis, optabs, DF, reload, vectorizer, loop analysis, options, diagnostics, common target helpers, and memory-tagging support. This is expected because default hooks bridge front ends, the middle end, and backend code generation.

## Integration points
`target-def.h` binds many `targetm` slots to these functions. Backends override individual hooks when their ABI or ISA diverges from the generic policy. Middle-end passes then call through `targetm` for legality checks, cost estimates, builtin lowering, stack protection, addressing, vector mode selection, and backend capability discovery.

## Risks
Because these defaults are shared by many targets, a behavior change can have broad cross-target impact. Several hooks still defer to legacy macros or assume conventional modes like `word_mode`, so unusual targets are vulnerable if they forget to override a generic default. Cost-model defaults are also inherently heuristic and can regress optimization quality without causing obvious correctness failures.

## Test/build signals
Coverage is diffuse rather than local. Bootstrap builds, backend-specific tests, vectorizer regressions, ABI/calling-convention tests, warning tests, and PCH checks all exercise different slices of this file. The migration comment at the top signals another build-time role: keeping old macro-based targets working while callers are converted to hook-based dispatch.
