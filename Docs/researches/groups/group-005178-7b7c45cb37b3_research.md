## `sources/llvm-project/clang/test/CodeGen/RISCV/attr-rvv-vector-bits-bitcast.c`
- Purpose: codegen test for `__attribute__((riscv_rvv_vector_bits(...)))` when fixed-length RVV objects are embedded in structs and accessed through fields, especially where Clang must bridge fixed storage and scalable IR vector types.
- Important symbols/config: typedefs for RVV scalar/vector and mask types; fixed aliases like `fixed_int64m1_t`, `fixed_float64m1_t`, `fixed_bool1_t`; `DEFINE_STRUCT` macro creates `{ x, y[3] }` layouts; `RUN` lines vary `-mvscale-min/max` across 1/2/4 to force 64/128/256-bit fixed VLENs.
- Dependencies/integration: uses target builtins/types (`__rvv_*`, `__riscv_v_fixed_vlen`) and checks LLVM bridging intrinsics such as `llvm.vector.insert.*` and `llvm.vector.extract.*`. Bool masks additionally use `bitcast` between byte vectors and `<vscale x ... x i1>`.
- Observed behavior: struct field offsets scale with fixed VLEN (`y[0]` starts at 8/16/32 bytes for `int64m1`/`float64m1`); scalar numeric vectors are loaded/stored as fixed vectors then inserted/extracted into scalable IR; `vbool1_t` storage is byte-packed and reinterpreted.
- Risks/study notes: mask layout is not “native i1 in memory”; it is byte-vector storage plus IR bitcasts. TBAA is forced to omnipotent char, so aliasing expectations are deliberately loose here. Preprocessor-gated bool types (`bool16/32/64`) define coverage expectations for larger fixed VLENs, but the visible checked functions only exercise `bool1`.

## `sources/llvm-project/clang/test/CodeGen/RISCV/attr-rvv-vector-bits-call.c`
- Purpose: verifies call/return compatibility between sizeless RVV types and fixed-length RVV types created with `riscv_rvv_vector_bits`, plus direct intrinsic calls using mixed fixed/scalable operands.
- Important symbols/config: `fixed_int32m1_t`, `fixed_float64m1_t`, `fixed_bool1_t`, `fixed_bool4_t`; `sizeless_callee`, `fixed_callee`, and `*_caller` functions probe ABI-neutral identity paths; `RUN` uses `-mvscale-min=max=4`.
- Dependencies/integration: includes `<riscv_vector.h>` and calls RVV builtins `__riscv_vadd`, `__riscv_vfadd`, `__riscv_vmand`, which lower to `llvm.riscv.*` intrinsics.
- Observed behavior: fixed and sizeless forms of the same logical RVV type share the same scalable LLVM IR signature here, so identity calls become trivial `ret` paths; builtin VL arguments are derived from `__riscv_v_fixed_vlen` divided by element or mask ratio.
- Risks/study notes: this is a narrow ABI/codegen equivalence check, not a semantic VL-safety test. For masks, the expected VL constants differ materially (`256` for `bool1`, `64` for `bool4`), which is easy to get wrong when reviewing frontend lowering.

## `sources/llvm-project/clang/test/CodeGen/RISCV/attr-rvv-vector-bits-cast.c`
- Purpose: tests explicit conversions among fixed RVV types, sizeless RVV types, and GNU fixed-size vectors declared with `vector_size`.
- Important symbols/config: repeated fixed aliases for `int32m1`, `float64m1`, `bool1/4/32`; `gnu_int32m1_t` is `int32_t __attribute__((vector_size(__riscv_v_fixed_vlen / 8)))`; conversion helpers `to_*` and `from_*`.
- Dependencies/integration: uses direct return-value compatibility for fixed<->sizeless paths and `llvm.vector.insert/extract` for GNU fixed vector interop; checks char-based TBAA metadata on memory traffic.
- Observed behavior: RVV fixed/sizeless conversions are ABI no-ops in LLVM IR; GNU vector interop is memory-based for returns/arguments, with `<8 x i32>` fixed vectors inserted into or extracted from scalable `<vscale x 2 x i32>` under the chosen VLEN.
- Risks/study notes: GNU vectors are not treated as RVV-native even when bit width matches, so conversions can introduce loads/stores and `sret` returns. The duplicate `fixed_float64m1_t` typedef is harmless test redundancy but worth noticing when scanning.

## `sources/llvm-project/clang/test/CodeGen/RISCV/attr-rvv-vector-bits-codegen.c`
- Purpose: broader codegen regression test for fixed-length RVV globals, locals, pointer dereference, array decay, masked arithmetic, and bool-mask materialization.
- Important symbols/config: fixed aliases for `int32m1/m2`, `int16m4`, `int8m8`, `bool1/4/32`; globals like `global_vec`, `global_vec_m2`, `global_bool*`; functions `test_bool1`, `test_bool4`, `test_bool32`, pointer/array helpers, and `test_cast*`.
- Dependencies/integration: includes `<riscv_vector.h>`; RVV builtins lower to `llvm.riscv.vmand` and masked/unmasked `llvm.riscv.vadd`; bridging uses `llvm.vector.insert/extract`, plus mask byte-vector bitcasts and subvector extraction for `bool32`.
- Observed behavior: fixed globals are stored in IR as fixed vectors, then converted to scalable vectors at use sites; `bool32` is especially notable because a 1-byte fixed object becomes `<vscale x 8 x i1>` via bitcast and is then sliced down to `<vscale x 2 x i1>`.
- Risks/study notes: the file stresses corner cases where memory representation and register representation differ. Pointer and array tests confirm ordinary C object semantics still work for fixed RVV types, but through inserted/extracted fixed vectors rather than first-class scalable memory objects.

## `sources/llvm-project/clang/test/CodeGen/RISCV/attr-rvv-vector-bits-globals.c`
- Purpose: targeted test for reading and writing fixed-length RVV globals across different fixed VLEN settings.
- Important symbols/config: fixed globals `global_i64`, `global_bool1`, `global_bool4`, and conditionally `global_bool32`; `RUN` lines cover mvscale 1 and 4 only; conditional typedef/global for `bool32` depends on `__riscv_v_fixed_vlen >= 256`.
- Dependencies/integration: uses frontend RVV fixed-type attribute machinery plus `llvm.vector.insert/extract`; bool paths use byte-vector storage and bitcasts, with `bool32` requiring insert-to-larger-mask then bitcast/extract.
- Observed behavior: numeric globals are stored directly as fixed vectors of size determined by VLEN; bool globals scale in byte width with VLEN and alignment, except small mask forms like `bool32` that stay byte-sized until VLEN is large enough to exist.
- Risks/study notes: alignment changes materially with VLEN and mask density (`bool4` is align 2 at 64-bit VLEN but align 8 at 256-bit VLEN). This file is useful for understanding the object ABI side of fixed RVV storage, not just call lowering.

## `sources/llvm-project/clang/test/CodeGen/RISCV/attr-rvv-vector-bits-types.c`
- Purpose: exhaustive layout/ABI inventory for valid fixed-width RVV aliases, structs, unions, globals, arrays, locals, and local arrays across VLENs 64/128/256/512/1024.
- Important symbols/config: huge matrix of RVV base typedefs (`mf8` through `m8`, ints/uints/floats/bools), fixed aliases using `riscv_rvv_vector_bits`, `DEFINE_STRUCT`, `DEFINE_UNION`, global declarations, and dummy function `f()` to force allocas.
- Dependencies/integration: depends entirely on frontend type lowering for `__rvv_*` types and `__riscv_v_fixed_vlen`; no RVV builtins are called. `FileCheck` validates emitted LLVM IR type spellings, global definitions, and allocas.
- Observed behavior: fixed RVV types become plain fixed LLVM vectors in memory/object layout. Bool types are represented as byte vectors rather than `<... x i1>` objects, with granularity and alignment widening as VLEN grows. Fractional LMUL types (`mf2/mf4/mf8`) only appear in local arrays here.
- Risks/study notes: this is the key reference file for memory representation rules. It shows that “same semantic RVV family” does not imply same storage kind as scalable IR vectors, and that bool storage is especially non-obvious. Good file for building a size/alignment mental model.

## `sources/llvm-project/clang/test/CodeGen/RISCV/bfloat-abi.c`
- Purpose: ABI test for returning and passing structs containing `__bf16` fields on RISC-V 32-bit and 64-bit targets.
- Important symbols/config: small aggregate types `bfloat1` through `bfloat5`, plus mixed `float`/`__bf16` structs; functions `h1`..`h5`, `fh`, `fh2`, `fh3`, `hf`, `h2f`; `RUN` compares `riscv64` vs `riscv32`.
- Dependencies/integration: relies on Clang’s aggregate ABI lowering and emitted LLVM coercions (`i16`, `i32`, `i48`, `i64`, `[2 x i32]`, `[2 x i64]`, or `sret`). `llvm.memcpy` appears for odd-sized packed returns like 6 or 10 bytes.
- Observed behavior: RV64 returns many small bf16 aggregates in integer scalars or small integer arrays; RV32 often falls back earlier to `[2 x i32]` or explicit `sret`. Mixed float/bfloat layouts preserve alignment padding, visible in store alignments and returned coercion sizes.
- Risks/study notes: the interesting cases are not arithmetic but packing and alignment. Odd-sized aggregates (`bfloat3`, `bfloat5`, `floatbfloat3`) are the ABI stress points; memcpy-based coercion indicates the backend ABI wants a widened return container rather than direct fieldwise returns.

## `sources/llvm-project/clang/test/CodeGen/RISCV/bfloat-mangle.cpp`
- Purpose: verifies C++ name mangling for a function taking `__bf16` on RISC-V.
- Important symbols/config: single function `void foo(__bf16)`; expected mangled name `_Z3fooDF16b`.
- Dependencies/integration: depends on Clang C++ mangler and LLVM IR parameter type `bfloat`.
- Observed behavior: both RV32 and RV64 use the same mangled symbol and the same simple IR signature.
- Risks/study notes: tiny file, but it locks down ABI-surface stability for overload resolution and linkage. If `__bf16` mangling changes, this is the regression tripwire.

## `sources/llvm-project/clang/test/CodeGen/RISCV/bitint.c`
- Purpose: tests RISC-V ABI/codegen for `_BitInt(N)` arithmetic and float conversion across widths below register size, just above it, and far above it.
- Important symbols/config: functions for `_BitInt(17)`, `(32)`, `(65)`, `(77)`, `(200)` in signed/unsigned/default forms; conversions `test_bitint_200_to_float` and `test_float_to_bitint_200`; `RUN` variants for RV64, RV32, and RV32 with `-fforce-enable-int128`.
- Dependencies/integration: exercises Clang ABI lowering into raw LLVM integer widths (`i17`, `i65`, `i200`) and widened storage containers (`i128`, `i256`) with `sret`/by-pointer passing when native register passing is not viable. TBAA metadata is checked on memory loads/stores for oversized values.
- Observed behavior: RV64 can directly pass/return up to 77-bit values in IR scalars; RV32 lowers 65/77-bit values through pointers to `i128` containers, truncating and re-extending around the real width. Width 200 always uses `i256` containers on both targets.
- Risks/study notes: signedness affects ABI attributes (`signext`/`zeroext`) for narrow register-passed cases and `sext`/`zext` back into container widths for aggregate-lowered cases. This file is a strong guide to how Clang separates semantic bit width from transport/storage width.

## `sources/llvm-project/clang/test/CodeGen/RISCV/builtin-cpu-is-error.c`
- Purpose: negative test for `__builtin_cpu_is` validation on RISC-V.
- Important symbols/config: single call `__builtin_cpu_is("generic-rv64")`; `RUN` uses `not` and checks stderr.
- Dependencies/integration: frontend builtin name validation only.
- Observed behavior: unsupported CPU strings are rejected with `error: invalid cpu name for builtin`.
- Risks/study notes: this file documents the existence of a fixed accepted-name table rather than arbitrary target CPU strings.

## `sources/llvm-project/clang/test/CodeGen/RISCV/builtin-cpu-is.c`
- Purpose: positive codegen test for `__builtin_cpu_is` against recognized RISC-V CPU names.
- Important symbols/config: functions for `"veyron-v1"`, `"spacemit-x60"`, `"sifive-p550"`; `RUN` pipes through `opt -passes=mem2reg` to stabilize the IR.
- Dependencies/integration: reads `@__riscv_cpu_model` and compares hashed/encoded fields stored at offsets 0, 8, and 16.
- Observed behavior: each builtin expands to a conjunction of integer comparisons against the model structure rather than a library call. The checked constants are opaque identifiers for vendor/uarch strings.
- Risks/study notes: this is tightly coupled to the internal layout/encoding of `__riscv_cpu_model`. The test is valuable for frontend lowering shape, but the magic constants are not self-describing and are brittle by design.

## `sources/llvm-project/clang/test/CodeGen/RISCV/builtins-riscv-mips.c`
- Purpose: verifies lowering of RISC-V MIPS-compatibility builtins when `+xmipsexectl` is enabled.
- Important symbols/config: includes `<riscv_mips.h>`; functions call `__mips_pause`, `__mips_ehb`, `__mips_ihb`; `RUN` uses `-target-feature +xmipsexectl`.
- Dependencies/integration: frontend builtin mapping to `llvm.riscv.mips.pause`, `.ehb`, and `.ihb` intrinsics.
- Observed behavior: each wrapper becomes a single tail call to the corresponding LLVM intrinsic.
- Risks/study notes: small but ABI/toolchain-relevant because it proves these compatibility builtins exist only under the feature gate and bypass normal library calls.

## `sources/llvm-project/clang/test/CodeGen/RISCV/fpconstrained.c`
- Purpose: checks strict/precise/fast floating-point lowering on RISC-V for a simple addition under different frontend FP modes.
- Important symbols/config: globals `f0`, `f1`, `f2`; one function `foo`; `RUN` matrix covers strict rounding/exceptions, `ffp-contract=fast`, `ffast-math`, and `fexperimental-strict-floating-point`.
- Dependencies/integration: validates selection between plain `fadd` forms and `llvm.experimental.constrained.fadd.f32` with different rounding and exception metadata.
- Observed behavior: strict modes use constrained intrinsics with `round.dynamic` or `round.tonearest` and exception modes `strict`/`maytrap`; precise mode emits `fadd contract`; fast-math emits progressively broader fast-math flags.
- Risks/study notes: the file demonstrates frontend policy mapping, not RISC-V-specific instruction selection. The key study point is how the same source expression changes IR contract based on exception and rounding settings.
