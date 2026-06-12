# Research: sources/gcc/gcc/varasm.h

## Purpose
`varasm.h` is a small interface header for GCC's variable-assembly layer. It exposes the middle-end and back-end entry points used to assign RTL to declarations, validate static initializers, manage symbol/linkage properties such as weak/alias/COMDAT handling, choose TLS models, and finalize variable-assembly state. The file is intentionally declarative: it defines the contract that implementation files such as symbol-table and output code use when they need object emission services.

## Important APIs/Data Structures
- `cold_function_name`: global `tree` used to name the cold partition of split functions for debug/symbolization consumers.
- Declaration/RTL APIs: `make_decl_rtl`, `make_decl_rtl_for_debug`, `tree_output_constant_def`, `assemble_static_space`, `assemble_trampoline_template`.
- Symbol/linkage APIs: `make_decl_one_only`, `supports_one_only`, `resolve_unique_section`, `declare_weak`, `merge_weak`, `assemble_alias`.
- Reachability/reference APIs: `mark_referenced`, `mark_decl_referenced`, `notice_global_symbol`, `process_pending_assemble_externals`.
- Naming/TLS APIs: `set_user_assembler_name`, `decl_replaceable_p`, `decl_binds_to_current_def_p`, `decl_default_tls_model`.
- Constant-initializer validation: `initializer_constant_valid_p`, `initializer_constant_valid_for_bitfield_p`, `constructor_static_from_elts_p`.
- Section/finalization APIs: `switch_to_comdat_section`, `init_varasm_status`, `varasm_cc_finalize`.

## Control Flow
The header itself has no executable control flow. The important behavioral flow is implied by the interface layering:
1. Front ends and IPA/codegen phases ask varasm to classify declarations and constants.
2. Varasm assigns RTL and section decisions to declarations.
3. Emission code uses the weak/alias/COMDAT APIs to materialize linker-visible symbol relationships.
4. Late compilation phases call finalization hooks such as `process_pending_assemble_externals` and `varasm_cc_finalize`.

## Dependencies
- Uses GCC core IR types `tree`, `rtx`, and `section`.
- Depends on TLS model enum definitions and symbol/section abstractions supplied elsewhere in GCC.
- Serves as a dependency of files that need variable emission or symbol-property queries; `varpool.cc` in this work item includes it directly.

## Integration Points
- Symbol-table code uses `decl_replaceable_p`, `decl_default_tls_model`, and alias/weak helpers to decide availability and object emission.
- Constant-folding and static-initializer classification use the initializer validation APIs.
- Debug and codegen code use the RTL and cold-function naming hooks.
- Section-placement logic integrates with COMDAT and unique-section support via `switch_to_comdat_section` and `resolve_unique_section`.

## Risks
- Because the file is only an API surface, correctness depends on all callers honoring subtle semantic distinctions such as "replaceable" vs. "binds to current definition".
- Misuse of `initializer_constant_valid_p` or `constructor_static_from_elts_p` can lead to accepting invalid static initializers or missing foldable ones.
- Alias/weak/COMDAT routines are linker- and target-sensitive; callers that assume universal support may introduce target regressions.

## Test/Build Signals
- No selftests or build logic live in this header.
- Practical build signal comes from successful compilation of downstream users and link/debug behavior in files that include it, such as `varpool.cc` and `vmsdbgout.cc`.

