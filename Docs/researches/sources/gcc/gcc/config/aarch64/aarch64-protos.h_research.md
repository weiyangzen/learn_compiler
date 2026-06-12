# Research: sources/gcc/gcc/config/aarch64/aarch64-protos.h

## Purpose
This header is the main declaration hub for the AArch64 backend. In the visible sections, it defines address/symbol classification enums, many cost-model structures, vector issue descriptors, and the `tune_params` layout used across the target.

## Important APIs/data structures
- Address and symbol enums such as `aarch64_symbol_type`, `aarch64_addr_query_type`, `aarch64_salt_type`, and `aarch64_address_type` define backend classification vocabularies.
- Cost structures include `scale_addr_mode_cost`, `cpu_addrcost_table`, `cpu_regmove_cost`, `simd_vec_cost`, `sve_vec_cost`, `aarch64_base_vec_issue_info`, `aarch64_simd_vec_issue_info`, `aarch64_sve_vec_issue_info`, `aarch64_vec_issue_info`, `cpu_vector_cost`, `cpu_branch_cost`, `cpu_approx_modes`, and `cpu_prefetch_tune`.
- The visible `tune_params` portion shows scalar/vector costing knobs, reassociation widths, division thresholds, autoprefetcher mode, `extra_tuning_flags`, `prefetch`, `ldp_policy_model`, `stp_policy_model`, and `dispatch_constraints`.
- The header also exposes the `tune_params::aarch64_autoprefetch_model` enum used by the JSON printer/parser.

## Control flow
- The header itself is declarative. It provides type and function declarations that implementation files consume.
- Comments are extensive and explain semantic intent, especially for relocation categories, address legality queries, vector issue heuristics, and tune-model policy fields.

## Dependencies
- Includes `input.h` and `config/arm/aarch-common.h`.
- Pulls in enums from `aarch64-tuning-enums.def` and relies on many GCC core types such as `machine_mode`, `HOST_WIDE_INT`, and vector helpers.
- Its structures are consumed by JSON tuning code, scheduling code, pair-fusion policy checks, and vector-cost logic elsewhere in the backend.

## Integration points
- `tune_params` is the central integration object for JSON tuning parser/printer, dispatch scheduling, pair fusion, and many other AArch64 heuristics.
- `dispatch_constraint_info *dispatch_constraints` is the direct link to `aarch64-sched-dispatch.cc`.
- `ldp_policy_model` and `stp_policy_model` are read by `aarch64-ldp-fusion.cc`.
- The cost-model structs define the shape that generated JSON serialization code traverses.

## Risks
- This header is a broad binary/source contract within the backend; structural changes ripple into generators, tables, and many implementation units.
- Comments note deliberate placement of `prefetch` at the end for merge/type-check protection, signaling prior fragility around tune-parameter layout drift.
- Partial initialization of pointer-backed substructures is a recurring risk because several consumers expect inherited base models.

## Test/build signals
- Because many translation units include this header, mistakes here usually surface as widespread compile failures.
- The rich comments and detailed structure layout indicate it is authoritative target-contract code rather than incidental declarations.
- JSON tuning selftests indirectly validate parts of the `tune_params` surface exposed here.
