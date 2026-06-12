# Research: sources/gcc/gcc/config/loongarch/loongarch-protos.h

## Purpose

This header is the master prototype catalog for the LoongArch GCC backend. It collects the public declarations for code generation, address classification, vector lowering, builtins, atomic expansion, target attributes, function multiversioning, and various backend hooks implemented across the target's `.cc` files. It also defines the backend's symbol-classification enum used in relocation and addressing logic.

## Important APIs and Data Structures

- `enum loongarch_symbol_type` classifies symbolic addresses and TLS wrappers: `SYMBOL_GOT_DISP`, `SYMBOL_PCREL`, `SYMBOL_PCREL64`, `SYMBOL_TLS`, `SYMBOL_TLS_IE`, `SYMBOL_TLS_LE`, `SYMBOL_TLSGD`, `SYMBOL_TLSLDM`. This is foundational for relocation choice and address legalization.
- Prototypes grouped around prologue/epilogue and frame logic include `loongarch_expand_prologue`, `loongarch_expand_epilogue`, `loongarch_can_use_return_insn`, `loongarch_initial_elimination_offset`, `loongarch_return_addr`, `loongarch_eh_uses`, and `loongarch_epilogue_uses`.
- Addressing and constant materialization APIs include `loongarch_symbolic_constant_p`, `loongarch_unspec_address`, `loongarch_strip_unspec_address`, `loongarch_legitimize_move`, `loongarch_legitimize_call_address`, `loongarch_address_insns`, `loongarch_const_insns`, and the split helpers for constants and symbol types.
- Move and branch emission hooks include `loongarch_emit_move`, `loongarch_output_move`, `loongarch_emit_binary`, and multiple conditional-branch output/expansion helpers.
- Vector support is extensive: predicates for constant-vector forms, initialization, permutation, extract, reduction, widening, compare, conditional-expression lowering, and shuffle generation are all declared here.
- `union loongarch_gen_fn_ptrs` is a small adapter used by `loongarch_expand_atomic_qihi` to pass machine-generated RTL constructor functions with varying arity.
- Target attribute and FMV-related entry points are `loongarch_option_valid_attribute_p`, `loongarch_process_target_attr`, `loongarch_parse_fmv_features`, `get_feature_mask_for_version`, and `loongarch_compare_version_priority`.
- Builtin integration is represented by `loongarch_cpu_cpp_builtins`, `loongarch_init_builtins`, `loongarch_builtin_decl`, `loongarch_expand_builtin`, and `loongarch_build_builtin_va_list`.

## Control Flow

1. The header does not implement behavior itself; its role is to centralize declarations so the backend can compile with consistent signatures.
2. Front-end and middle-end hooks call many of these routines indirectly through target hook tables or generated machine-description code.
3. Code generation phases use the declaration groups in a pipeline: address classification and legalization feed move/constant emission, which feeds branch/vector/atomic lowering, which then feeds assembly output helpers.
4. Attribute and multiversioning declarations form a parallel control path used during parsing/semantic analysis rather than RTL expansion.

## Dependencies

- Includes `common/config/loongarch/cpu-features.h` for `loongarch_fmv_feature_mask` and related FMV feature definitions.
- Depends pervasively on GCC internal types such as `rtx`, `rtx_insn`, `tree`, `machine_mode`, `reg_class`, `cpp_reader`, `location_t`, `auto_vec`, and `string_slice`, all supplied by surrounding GCC headers.
- Function groups are implemented across several LoongArch backend files such as `loongarch.cc`, `loongarch-c.cc`, and `loongarch-target-attr.cc`.

## Integration Points

- This header is the compile-time contract between the LoongArch backend implementation files and the rest of GCC.
- Machine description output code, target hooks, builtin expansion, and attribute parsing all rely on these declarations staying in sync with their definitions.
- The symbol-type enum connects relocation-aware logic in the backend to assembler/linker-facing address forms.
- FMV and `target` attribute APIs tie the backend into GCC's generic attribute and function-versioning framework.

## Risks

- Because this file aggregates a large number of declarations, stale prototypes or signature drift can create broad build failures or subtler ABI mismatches across backend translation units.
- The symbol-type enum is protocol-like state shared by multiple address-handling routines; adding a new symbol class requires coordinated updates across consumers.
- The mix of C and C++-style declarations, optional default arguments, and GCC-specific container types means include-order mistakes can be hard to diagnose.
- Many declarations expose low-level RTL contracts. If semantics change without renaming, downstream callers may still compile while generating incorrect RTL.

## Test and Build Signals

- This header is a strong compile-time signal: backend build success depends on every declaration matching its implementation and on all required GCC internal types being visible.
- The comments explicitly identify implementation homes for key function groups (`loongarch.cc`, `loongarch-c.c`), which helps trace linkage failures.
- The breadth of declarations indicates wide test surface area: prologue/epilogue, vectorization, atomics, builtins, and target attributes all depend on this contract.
- No direct runtime tests live here; verification is indirect through target backend compilation, GCC testsuite execution, and successful linkage of all LoongArch backend objects.
