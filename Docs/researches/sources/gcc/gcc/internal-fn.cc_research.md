# Research: sources/gcc/gcc/internal-fn.cc

## Purpose
`internal-fn.cc` is the implementation hub for GCC internal functions. It turns the catalog in `internal-fn.def` into runtime metadata, support predicates, and RTL expanders for `IFN_*` calls. The file spans three main responsibilities: generating lookup tables from the X-macro list, answering target/type questions about direct optab-backed internal functions, and lowering many internal calls into RTL instructions, library calls, or hard failure stubs when earlier passes were expected to eliminate them.

## Important APIs/Data Structures
- Metadata tables built from `internal-fn.def`:
  - `internal_fn_name_array`
  - `internal_fn_flags_array`
  - `internal_fn_fnspec_array`
  - `direct_internal_fn_array`
- Lookup and pairing helpers:
  - `lookup_internal_fn`
  - `lookup_hilo_internal_fn`
  - `lookup_evenodd_internal_fn`
- Direct-function support layer:
  - `direct_internal_fn_types`
  - `direct_internal_fn_optab`
  - `direct_internal_fn_supported_p`
  - `vectorized_internal_fn_supported_p`
- Semantic classification helpers:
  - conditional mapping helpers like `get_conditional_internal_fn`, `get_len_internal_fn`, `conditional_internal_fn_code`, `get_unconditional_internal_fn`
  - operand-position helpers such as `internal_fn_len_index`, `internal_fn_else_index`, `internal_fn_mask_index`, `internal_fn_stored_value_index`, `internal_fn_alias_ptr_index`, `internal_fn_offset_index`, and `internal_fn_scale_index`
  - memory-kind predicates `internal_load_fn_p`, `internal_store_fn_p`, `internal_gather_scatter_fn_p`
- Expansion utilities:
  - `create_call_lhs_operand`, `assign_call_lhs`, `expand_fn_using_insn`
  - partial memory helpers like `expand_call_mem_ref` and `add_mask_else_and_len_args`
  - many family-specific expanders such as `expand_partial_load_optab_fn`, `expand_vec_cond_mask_optab_fn`, `expand_addsub_overflow`, `expand_mul_overflow`, `expand_UNIQUE`, `expand_DEFERRED_INIT`, and `expand_internal_call`

## Control Flow
- Initialization starts by instantiating metadata from `internal-fn.def`. `lookup_internal_fn` lazily builds a name-to-enum hash table. `init_internal_fns` materializes fnspec strings only for entries that define them.
- For direct internal functions, support flow is:
  - derive the relevant type pair using `direct_internal_fn_types`
  - choose the optab with `direct_internal_fn_optab`, including signed/unsigned selection when needed
  - reject mismatched type/mode pairs through `type_strictly_matches_mode_p`
  - query optab handlers to decide target support in `direct_internal_fn_supported_p`
- For higher-level interpretation, conditional helpers map between tree codes, unconditional IFNs, and conditional or length-predicated IFNs. `can_interpret_as_conditional_op_p` normalizes either a `gassign` or an internal call into a conditional operation description.
- Expansion flow ends in `expand_internal_call`, which dispatches through the generated expander table. The concrete expander then:
  - extracts GIMPLE operands
  - computes or canonicalizes memory references and mask/len operands
  - selects an optab or target hook
  - emits RTL with `expand_insn`, library calls, or direct moves
  - writes back the result through `assign_call_lhs`
- Several expanders intentionally call `gcc_unreachable()` because they are not true backend operations; they are placeholders that earlier middle-end passes must lower away, such as some OpenMP SIMT nodes, vectorizer-only markers, or sanitizer placeholders.
- The overflow and UBSan sections implement substantial custom control flow, including range-sensitive fast paths, mode widening retries, fallback algorithms when no dedicated overflow insn exists, and emission of sanitizer runtime calls on overflow.

## Dependencies
- Pulls in a large cross-section of GCC middle-end and backend headers: RTL generation, optabs, trees, gimple, range analysis, builtins, sanitizers, target hooks, and language hooks.
- Depends directly on `internal-fn.def` and `internal-fn.h`.
- Uses target facilities heavily:
  - optab handler queries for direct operations
  - `targetm` hooks for SIMT, OpenACC, memory tagging, and vectorization preference
  - libfunc naming and emission for `_BitInt`, HWASan fallback, and other runtime-assisted operations
- Overflow expansion depends on range analysis (`gimple-range`) and machine-mode support to choose between direct insns, widened arithmetic, highpart arithmetic, or conservative fallback paths.

## Integration Points
- This file is the bridge between GIMPLE internal calls and backend RTL, so almost every pass that creates an `IFN_*` eventually depends on it.
- Vectorization and if-conversion rely on the direct-function metadata and conditional-op interpretation helpers.
- Sanitizer passes depend on the specialized expanders and on the convention that some placeholder IFNs must already have been rewritten before final expansion.
- OpenMP/OpenACC lowering uses both metadata helpers and target-hook based expanders for SIMT and accelerator abstractions.
- Backend target descriptions integrate via optabs, insn codes, and target hooks rather than by editing this file for each architecture.

## Risks
- The file is large and multiplexes many unrelated semantics. Changes in one family can inadvertently affect generated tables, dispatch, or common helper assumptions.
- `internal-fn.def` and this file must stay synchronized. New entries need expander coverage, support coverage, and often argument-index coverage.
- Many paths rely on “should already be lowered” invariants enforced by other passes. If pass ordering changes or a transformation misses a case, expansion fails hard with `gcc_unreachable()`.
- The overflow logic is particularly subtle: it mixes range reasoning, signedness reinterpretation, mode promotion, and target capability checks. Errors here can miscompile quietly.
- Mode/type validation is intentionally strict for direct IFNs; target-specific boolean-mask mode exceptions are special-cased. Missing such exceptions can cause false negatives in support checks.

## Test/Build Signals
- Build signal is strong because this file compiles against many generated tables, target interfaces, and macro expansions.
- Runtime signal quality varies by feature:
  - vector and masked-operation tests exercise support predicates and optab lowering
  - sanitizer suites stress overflow/HWASan/ASan/TSan paths
  - OpenMP/OpenACC tests cover the SIMT and accelerator abstractions
  - `_BitInt` and coroutine functionality depend on more specialized, less central paths
- Many regressions will not appear as compile failures; they show up only under target-specific execution tests or middle-end optimization coverage.
