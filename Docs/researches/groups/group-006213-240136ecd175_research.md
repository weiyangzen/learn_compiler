## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsSystemZ.td`

Purpose: TableGen source for SystemZ-specific LLVM IR intrinsics. It defines reusable class/multiclass templates for common signature shapes, then instantiates target-prefixed `s390` intrinsics for transactional execution, vector facilities, floating-point control, and bit-manipulation instructions.

Important symbols/configuration:
- Signature templates such as `SystemZUnaryConv`, `SystemZBinaryConv`, `SystemZTernaryInt`, `SystemZQuaternaryIntCC` encode recurring operand/result shapes and attributes.
- `ClangBuiltin<"__builtin_s390_*">` and a few non-`s390` builtins like `__builtin_tend` bind Clang front-end builtins to LLVM intrinsics.
- `let TargetPrefix = "s390"` scopes generated intrinsic names to the backend target namespace.
- Attribute flags are ABI/codegen-relevant here: `IntrNoMem`, `IntrReadMem`, `IntrWriteMem`, `IntrArgMemOnly`, `IntrNoDuplicate`, `IntrNoReturn`, `Throws`, plus `ImmArg<ArgIndex<...>>` for immediate operands.
- Multiclasses such as `SystemZBinaryBHFG`, `SystemZCompareBHFG`, `SystemZTernaryExtBHF` expand one logical operation across multiple vector lane widths and element types.

Dependencies:
- Depends on LLVM TableGen intrinsic infrastructure: `Intrinsic`, `DefaultAttrsIntrinsic`, LLVM type aliases like `llvm_v16i8_ty`, `llvm_i128_ty`, `llvm_anyfloat_ty`, and builtin-binding support via `ClangBuiltin`.
- Implicitly consumed by LLVM intrinsic enumeration/codegen generation and by Clang builtin lowering for SystemZ.

Integration role:
- Central contract layer between Clang builtins, LLVM IR intrinsic IDs, and the SystemZ backend’s instruction selection/legalization.
- Encodes memory behavior and immediate-operand constraints that later optimization and instruction selection rely on.
- The vector sections mirror ISA facility groupings, so this file is effectively the backend-visible intrinsic surface for multiple SystemZ architectural extensions.

Risks:
- Repetition through multiclass expansion reduces boilerplate but makes accidental signature drift across variants easy to miss.
- `ImmArg` positions are critical; an off-by-one change would silently mis-model constant-only operands.
- Intrinsics returning `{value, cc}` pairs via extra `llvm_i32_ty` are semantically special; callers and lowering code must agree on condition-code packing.
- Mixed use of plain `Intrinsic` vs `DefaultAttrsIntrinsic` suggests attribute defaults matter for optimization correctness on memory-reading instructions.

Study notes:
- Read this as two layers: generic signature templates first, then concrete ISA-feature instantiations.
- The suffix conventions are meaningful: `b/h/f/g/q` track element/result width families; `s` often denotes condition-code-returning forms.
- The transactional-execution block is smaller and easier to anchor on before moving into the large vector section.
- For backend tracing, likely next stops would be SystemZ builtin lowering and instruction selection code, but those files are not in scope here.

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsVE.td`

Purpose: Defines LLVM intrinsics for the VE target, mixing a small hand-written set with a generated bulk include.

Important symbols/configuration:
- `let TargetPrefix = "ve"` places these intrinsics in the VE namespace.
- Hand-written builtins:
  - `int_ve_vl_pack_f32p`, `int_ve_vl_pack_f32a` map Clang VE builtins to `llvm_i64_ty` results with memory-read attributes.
  - `int_ve_vl_extract_vm512u/l` and `int_ve_vl_insert_vm512u/l` manipulate predicate/mask vector types `v512i1` and `v256i1`.
- `DefaultAttrsIntrinsic` is used for the packing operations, while mask extract/insert use plain `Intrinsic` with `IntrNoMem`.
- `include "llvm/IR/IntrinsicsVEVL.gen.td"` pulls in auto-generated VE vector-length intrinsic definitions.

Dependencies:
- Depends on the same LLVM TableGen intrinsic framework and custom LLVM vector mask types `LLVMType<v256i1>` / `LLVMType<v512i1>`.
- Also depends on the generated file `IntrinsicsVEVL.gen.td`, which likely contains the majority of VE intrinsics; its contents are not visible here.

Integration role:
- Provides the manually maintained portion of the VE intrinsic API, especially cases that either predate or sit outside the generator pipeline.
- Serves as the entry point tying Clang VE builtins to LLVM IR intrinsic forms before backend lowering.

Risks:
- Since most VE definitions are generated elsewhere, hand-written entries can diverge in naming, attributes, or type conventions from generated ones.
- Memory-effect modeling on the pack intrinsics is minimal (`IntrReadMem` only visible here); if aliasing or argument-memory-only behavior matters, it must be handled consistently elsewhere.
- The include-based split means understanding full target coverage requires the generated file; this file alone is incomplete by design.

Study notes:
- This file is intentionally thin: treat it as a patch panel for special-case VE intrinsics plus a hook into generated definitions.
- The `u`/`l` suffixes on mask extract/insert likely represent upper/lower halves of a 512-bit mask split into 256-bit masks; that interpretation is strongly suggested by the visible types.
- If researching VE intrinsic coverage, the generated include is the next required artifact, but no claims about it should be made from this prompt alone.
