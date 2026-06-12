# Research: sources/gcc/gcc/config/i386/i386-expand.h

## Purpose
This header is the declaration surface for x86 RTL expansion helpers used after the generic GCC middle end has decided on operations but before final machine patterns are emitted. It centralizes i386-specific helpers for TLS/PIC address legalization, stack push/pop generation, builtin lowering, vector permutation expansion, reduction splitting, div/mod libcall expansion, and constant-to-broadcast conversion (`MAX_VECT_LEN`, `expand_vec_perm_d`, and the function declarations at lines 22-59).

## Important APIs/Data Structures
- `MAX_VECT_LEN` fixes the maximum permutation payload to 64 bytes, matching the comment that AVX-512 integer vectors top out at `V64QImode` here.
- `struct expand_vec_perm_d` is the key working record for vector permutation lowering. It carries the destination and inputs (`target`, `op0`, `op1`), a byte permutation table, vector mode metadata, element count, and flags for one-input and dry-run behavior.
- `legitimize_tls_address`, `ix86_GOT_alias_set`, and `legitimize_pic_address` expose address-materialization hooks that the rest of the backend can call while turning symbolic references into legal target RTL.
- `gen_push`, `gen_pushfl`, `gen_pop`, and `gen_popfl` define the target-side stack manipulation helpers used by prologue/epilogue and expansion code.
- `ix86_expand_builtin` is the entry point for lowering x86 builtins from trees into RTL.
- `ix86_vectorize_vec_perm_const`, `ix86_split_reduction`, and `ix86_convert_const_wide_int_to_broadcast` connect vector optimizations and constant handling back into i386-specific expansion logic.

## Control Flow
- There is no executable logic in this file; the control flow is architectural rather than procedural.
- Front-end or middle-end code includes this header, then calls the declared helpers from expansion passes, builtin handling, or RTL optimizers.
- Several declarations clearly pair with implementations in other i386 backend translation units. For example, `ix86_convert_const_wide_int_to_broadcast` is consumed by the scalar-to-vector conversion machinery in `i386-features.cc`.

## Dependencies
- The types show the direct dependencies: `rtx`, `rtx_insn`, `tree`, `const_tree`, `machine_mode`, `vec_perm_indices`, `alias_set_type`, and `tls_model`.
- The header assumes the including translation unit already has the GCC backend type universe available; it does not include the supporting headers itself.
- It is closely coupled to the i386 machine description because many declarations are only meaningful when the generated RTL patterns and target hooks exist.

## Integration Points
- Included by backend implementation files such as `i386-features.cc`, which uses `ix86_convert_const_wide_int_to_broadcast`.
- Serves as the expansion-side counterpart to mode definitions in `i386-modes.def` and feature-dependent transforms in `i386-features.cc`.
- The TLS/PIC helpers integrate with relocation handling, symbol references, and ABI-specific address materialization elsewhere in the i386 backend.
- The builtin and vector helpers integrate with GCC vectorization and intrinsic lowering pipelines.

## Risks
- Because this file is declaration-only, the main risks are interface drift and hidden coupling: changing signatures or assumptions here can silently break multiple implementation units.
- `expand_vec_perm_d` bakes in a fixed 64-byte permutation buffer. If future modes exceed that assumption, callers could mis-handle vector lengths unless the limit is updated consistently.
- The header exposes several ABI-sensitive helpers (`ix86_function_abi`, TLS/PIC legalization, push/pop generation). Incorrect callers can produce legal-looking but ABI-wrong RTL.

## Test/Build Signals
- Successful builds require all declarations here to match their out-of-line definitions exactly; mismatches would appear as compile or link failures in the i386 backend.
- Many consumers are RTL-generation paths, so regressions are likely to surface through GCC target tests that exercise builtins, PIC/TLS code generation, vector permutations, and ABI-specific prologues.
- The presence of narrowly targeted helper declarations is a signal that backend self-checking will mostly happen in the implementation files via `gcc_assert`, RTL recognizer failures, and target regression tests rather than in this header itself.
