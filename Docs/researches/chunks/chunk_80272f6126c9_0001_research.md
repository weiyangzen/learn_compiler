# Chunk Research: chunk_80272f6126c9_0001

Source path: `sources/rust/library/stdarch/crates/stdarch-gen-hexagon/hvx_hexagon_protos.h`
Line range: 1-5219

## Scope

This chunk is the opening and majority slice of LLVM's generated Hexagon HVX C intrinsic prototype header as vendored by the Rust `stdarch-gen-hexagon` crate. It starts with the LLVM license banner, the `_HVX_HEXAGON_PROTOS_H_` include guard, the `__HVX__` feature gate, and the `__BUILTIN_VECTOR_WRAP(a)` helper that maps builtin names to either `a ## _128B` for 128-byte HVX mode or `a` for the default mode.

The visible API is a generated list of preprocessor function-like macros named `Q6_*`. Each macro documents the Hexagon assembly syntax, C intrinsic prototype, instruction type, and execution slot metadata, then forwards to one or more Clang `__builtin_HEXAGON_*` builtins. Lines 1-5219 contain 472 visible `Q6_*` macro definitions or starts of definitions: 302 gated on `__HVX_ARCH__ >= 60`, 47 on `>= 62`, 40 on `>= 65`, 4 on `>= 66`, 71 on `>= 68`, 5 on `>= 69`, and the first 4 on `>= 73`.

The chunk ends inside the `__HVX_ARCH__ >= 73` block for `Q6_Vsf_equals_Vw`: the comment block and `#if` start are visible, but the `#define` body and closing `#endif` start after line 5219. The requested range is therefore not a syntactically complete standalone header slice even though the full source file continues cleanly.

## APIs And Data Defined

- `__BUILTIN_VECTOR_WRAP(a)` is the key local helper macro. It selects the 128-byte builtin spelling when `__HVX_LENGTH__ == 128`, otherwise preserving the base builtin name.
- The public C intrinsic surface is the set of `Q6_*` macros. They cover scalar extraction/splat helpers, vector pair high/low extraction, predicate boolean operations, predicated vector stores, arithmetic, shifting, comparison, pack/unpack, shuffle, interleave/deinterleave, multiply/accumulate, memory gather/scatter, and floating/fixed-point conversion operations.
- Most macros are simple one-to-one wrappers such as `Q6_Vw_vadd_VwVw(Vu,Vv)` to `__builtin_HEXAGON_V6_vaddw`, `Q6_V_vzero()` to `__builtin_HEXAGON_V6_vd0`, or `Q6_W_vcombine_VV(Vu,Vv)` to `__builtin_HEXAGON_V6_vcombine`.
- Predicate-producing or predicate-consuming macros often compose helper builtins. For example predicate logic converts predicate values through `__builtin_HEXAGON_V6_vandvrt`, applies helpers such as `pred_and`, `pred_or`, `pred_xor`, then converts back through `__builtin_HEXAGON_V6_vandqrt`.
- The visible return-shape prefixes include scalar `R`, predicate `Q`, vector `V*`, and vector-pair `W*` variants. Element/type encodings include signed and unsigned byte/half/word (`Vb`, `Vub`, `Vh`, `Vuh`, `Vw`, `Vuw`), half/single/q-format float encodings (`Vhf`, `Vsf`, `Vqf16`, `Vqf32`), and paired forms such as `Wh`, `Ww`, `Wsf`, and `Wqf32`.
- The v60 section is the largest visible baseline set. It includes absolute difference, absolute value, add/sub variants, alignment, logical operations, arithmetic shifts, average, count-leading-zero, combine/zero/assign, deal/delta, dot/deinterleaved multiply, equals/conversions, max/min, multiply and multiply-accumulate, mux/swap, pack, predicate comparisons, saturating/narrowing operations, shuffles, and vector memory operations.
- Later architecture sections add newer operations: v62 adds extended predicate/vector logic, gather/scatter and prefix-sum style operations; v65 adds carry/saturation, additional compare/conditional forms, and more memory operations; v66 adds a small set of additional vector operations; v68 adds half/single/q-format floating and fixed-point conversion, arithmetic, compare, min/max, multiply, and subtract forms; v69 adds saturating variable shift and unsigned-half multiply forms; v73 begins BF16/HF/SF conversion and arithmetic support before the chunk boundary.

## Control Flow

There is no runtime control flow in this header slice. Control flow is entirely preprocessor-controlled:

1. Inclusion first depends on the include guard `_HVX_HEXAGON_PROTOS_H_`.
2. All intrinsic definitions are hidden unless `__HVX__` is defined.
3. Builtin spelling depends on `__HVX_LENGTH__ == 128`.
4. Each intrinsic is conditionally exposed according to its `__HVX_ARCH__ >= N` block.
5. At call sites, a `Q6_*` macro expands directly into one or more compiler builtin calls. Compound predicate macros expand into nested helper builtin calls, so the apparent single intrinsic may lower through multiple builtin expressions before LLVM instruction selection.

The comments record instruction type and execution slot metadata, but this header does not enforce scheduling or slot constraints. Those constraints are enforced by the backend and by the semantics of the target builtin.

## State And Data Effects

- The chunk has no mutable C state of its own; it defines preprocessor substitutions.
- Expanded macro calls produce target-specific LLVM/Clang builtin operations over HVX vector, vector-pair, predicate, scalar, or pointer arguments.
- Pure arithmetic/logical/conversion macros affect only their returned vector, pair, predicate, or scalar values as seen by the caller.
- The visible `vmem`, `vgather`, `vscatter`, and `vscatteracc` families can read or write memory through pointer/address arguments after expansion. Their safety depends on the caller providing valid alignment, address, predicate, and vector-length assumptions for the target instruction.
- Predicate wrappers use vector representations internally through `vandvrt`/`vandqrt` with a `-1` mask operand. This representation detail is important for Rust generation because `HVX_VectorPred` is not always carried as a distinct builtin type through every helper expression.
- Saturating, rounding, narrowing, and type-conversion suffixes such as `_sat`, `_rnd`, `_rs16`, `Vhf`, `Vsf`, `Vqf16`, `Vqf32`, and `Vbf` encode semantic behavior in the macro name and selected builtin; callers rely on exact spelling to pick the correct hardware operation.

## Dependencies

- This header is read by `sources/rust/library/stdarch/crates/stdarch-gen-hexagon/src/main.rs`, which identifies it as copied from LLVM `clang/lib/Headers/hvx_hexagon_protos.h` for LLVM `22.1.0-rc1`.
- The generator parses `Assembly Syntax`, `C Intrinsic Prototype`, `Instruction Type`, `Execution Slots`, `#if __HVX_ARCH__ >= N`, and `#define Q6_*` lines to produce Rust wrappers under `sources/rust/library/stdarch/crates/core_arch/src/hexagon/`.
- The generator's parser depends on regular structure in this header: comment block followed by one `#define`, simple prototype spelling, and recognizable `__BUILTIN_VECTOR_WRAP(__builtin_HEXAGON_...)` expressions. Compound expressions require special handling for helper builtins such as `vandvrt`, `vandqrt`, `vandvrt_acc`, `vandqrt_acc`, and predicate helpers.
- The macros depend on Clang/LLVM Hexagon builtin names such as `__builtin_HEXAGON_V6_vaddw`, plus the 128-byte variants selected by token pasting through `__BUILTIN_VECTOR_WRAP`.
- Consumers require Hexagon HVX target predefines (`__HVX__`, `__HVX_LENGTH__`, `__HVX_ARCH__`) and C types such as `HVX_Vector`, `HVX_VectorPair`, `HVX_VectorPred`, and `Word32`, which are declared outside this chunk.
- Rust-side generated wrappers depend on rustc/LLVM target feature support. The local generator records `MAX_SUPPORTED_ARCH: u32 = 79`, so visible v81 content later in the full header is not necessarily emitted even though this chunk reaches only the start of v73.

## Risks And Invariants

- This is an automatically generated file; manual edits risk diverging from LLVM's authoritative Hexagon intrinsic definitions and from the Rust generator's parser expectations.
- Macro names are the API. Changing spelling, argument order, suffixes, or architecture guards can silently change which Rust wrapper is generated or whether it is generated at all.
- The line structure is part of the de facto input contract for `stdarch-gen-hexagon`. Multi-line macro bodies appear in the v73 region, so parser logic must correctly join or account for continuations rather than assuming every macro expression fits on one physical line.
- The `__BUILTIN_VECTOR_WRAP` token-pasting rule must remain paired with LLVM builtin naming. A wrong wrap decision would select the wrong builtin family for 64-byte versus 128-byte HVX mode.
- Compound predicate macros have higher risk than simple wrappers because they nest helper builtins and convert between predicate and vector representations. Misclassifying `HVX_VectorPred` as a plain vector, or dropping the `-1` mask operand, can produce incorrect semantics even if the code compiles.
- Memory macros (`vmem`, gather, scatter, scatter-accumulate) are unsafe at the semantic level because they expand to target memory operations controlled by vector predicates and address operands. Rust wrappers around these must remain `unsafe` and preserve pointer types and side effects.
- Architecture gates are correctness constraints, not documentation. Exposing a v68/v69/v73 macro under an earlier target feature can fail to compile or generate unavailable instructions.
- This chunk boundary cuts off the `Q6_Vsf_equals_Vw` definition. Chunk-local validation must not report a permanent missing `#endif` or missing macro body without checking the following chunk.

## Unresolved Cross-Chunk References

- The rest of `hvx_hexagon_protos.h` after line 5219 contains the body and closing guard for `Q6_Vsf_equals_Vw`, the remainder of the v73 BF16/HF/SF macros, later v79 and v81 operations, the closing `#endif /* __HVX__ */`, and the final include-guard `#endif`.
- Type declarations for `HVX_Vector`, `HVX_VectorPair`, `HVX_VectorPred`, and `Word32` are outside this header slice, so exact C ABI layout and Rust type mapping must be confirmed from the surrounding Clang/Rust target headers and generator code.
- Rust wrappers generated from this file live outside the chunk in `core_arch/src/hexagon/v64.rs` and `v128.rs`; this chunk alone does not show the final Rust signatures, target-feature attributes, or tests.
- The authoritative LLVM source and any local update procedure are outside this chunk. If this vendored header is refreshed, all macro counts, architecture availability, and generated wrappers need to be compared against the new LLVM version.
- Backend lowering for each `__builtin_HEXAGON_*` name is outside the header. The assembly syntax comments expose intended instruction mapping, but final instruction selection, diagnostics, and scheduling behavior come from LLVM's Hexagon backend.
