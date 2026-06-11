## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsVEVL.gen.td`

This chunk is a generated-looking LLVM TableGen intrinsic declaration file for the VE target’s vector-length (`vl`) builtin surface. Every visible declaration is scoped with `let TargetPrefix = "ve"` and maps a Clang builtin name like `__builtin_ve_vl_vaddul_vvvl` to an LLVM intrinsic symbol like `int_ve_vl_vaddul_vvvl`.

Important configuration and symbols:
- Uses `ClangBuiltin<"...">` to expose target-specific C/C++ builtin entry points.
- Uses `Intrinsic` and `DefaultAttrsIntrinsic` to define return types, operand types, and memory effects.
- Common vector payload type is `LLVMType<v256f64>`, even for many integer/logical operations, reflecting the VE vector register ABI representation in this table.
- Mask types are `LLVMType<v256i1>` and `LLVMType<v512i1>`, with lowercase/uppercase suffixes in builtin names (`m` vs `M`) distinguishing mask widths.
- Scalar operands include `i64`, `i32`, `f64`, `f32`, plus `llvm_ptr_ty` for memory operations.
- The last `i32` operand is consistently present on VL forms and appears to be the vector length operand.

Visible intrinsic families include:
- Vector loads: `vld*`, `vldnc*`, `vldu*`, `vldlsx*`, `vldlzx*`, `vld2d*`, with read-memory effects and optional passthrough vector forms.
- Stores and scatters: `vst*`, `vsc*`, `vscl*`, with `IntrWriteMem`, including masked variants.
- Gather-style reads: `vgt*`, `vgtnc*`, `vgtu*`, `vgtl*sx/zx*`, marked `IntrReadMem`.
- Prefetch: `pfchv*`, marked `IntrInaccessibleMemOrArgMemOnly`.
- Register/lane/mask utilities: `lsv`, `lvs*`, `lvm`, `svm`, `vmrg`, `vmrgw`, `vshf`, `vcp`, `vex`.
- Arithmetic/logical/vector ops: add/sub/mul/div/compare/min/max, bitwise `vand/vor/vxor/veqv`, shifts, population/count/bit-reversal, conversions, reductions, floating arithmetic and FMA families.
- Floating mask creation/comparison families: many `vfmk*` and `pvfmk*` variants for comparison predicates, NaN/number tests, and packed lower/upper mask forms.

Integration role: this file is part of LLVM IR intrinsic definition data. TableGen consumes these declarations to generate intrinsic IDs, overload/type metadata, builtin mappings, and memory-effect metadata used by Clang lowering, IR verification, optimization, and VE backend instruction selection.

Risks:
- The signatures are ABI-sensitive: operand ordering, mask width, scalar width, and passthrough vector placement must match Clang builtin headers and backend lowering patterns.
- Memory attributes are semantically important. Mislabeling a load/store/gather/scatter as `IntrNoMem` or using weak memory effects could let optimizers reorder code incorrectly.
- The suffix grammar is dense (`vvvl`, `vsvmvl`, `vvvMvl`, etc.); copy/paste or generator errors can silently create wrong builtin signatures.
- Because this is a partial chunk, later declarations are unavailable; no conclusion should be drawn about file completeness.

Study notes:
- Read suffixes as compact type encodings: `v` vector, `s` scalar, `m/M` mask, `l` vector length, with variants adding passthrough vectors or masks.
- Compare each intrinsic family by pattern rather than line by line; most forms differ only by scalar type, mask width, passthrough operand, or memory effect.
- For backend work, trace one builtin through Clang builtin emission, LLVM intrinsic ID generation, and VE instruction selection to validate the expected signature.
