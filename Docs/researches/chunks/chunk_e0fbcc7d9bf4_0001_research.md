# Chunk Research: chunk_e0fbcc7d9bf4_0001

Source: `sources/rust/library/stdarch/crates/core_arch/src/mips/msa.rs`  
Line range: 1-6635

## Scope

This chunk is the opening half of the Rust `core_arch::mips::msa` intrinsic module for MIPS SIMD Architecture. It defines the MSA vector newtypes, imports `crate::mem` for bit reinterpretation, declares the raw LLVM MIPS MSA intrinsics in an `unsafe extern "C"` block, and exposes the first long sequence of stable-shaped but unstable Rust wrappers.

The range contains 10 public vector types, 527 raw `msa_*` extern declarations, and 364 complete public `__msa_*` wrapper functions. The complete wrapper sequence starts at `__msa_add_a_b` and ends at `__msa_min_s_w`; line 6635 begins the doc comment for the next wrapper, `__msa_min_s_d`, but the function body is outside this chunk.

## APIs And Entry Points

- Vector type API: `v16i8`, `v8i16`, `v4i32`, `v2i64`, `v16u8`, `v8u16`, `v4u32`, `v2u64`, `v4f32`, and `v2f64`, all declared through the repository's `types!` macro and gated as `#[unstable(feature = "stdarch_mips", issue = "111198")]`.
- Raw backend API: an `#[allow(improper_ctypes)] unsafe extern "C"` block maps Rust declarations such as `msa_add_a_b`, `msa_fadd_w`, and `msa_maxi_u_d` to LLVM symbols like `llvm.mips.add.a.b`, `llvm.mips.fadd.w`, and `llvm.mips.maxi.u.d`.
- Public wrapper API: every complete wrapper is `pub unsafe fn`, `#[inline]`, `#[target_feature(enable = "msa")]`, and unstable under `stdarch_mips`. Test builds additionally use `#[cfg_attr(test, assert_instr(...))]` to assert the generated MSA instruction mnemonic.
- Complete integer and bit-manipulation families visible here include `add_a`, `adds_a`, `adds_s`, `adds_u`, `addv`, `addvi`, `and`, `andi`, `asub_s/u`, `ave_s/u`, `aver_s/u`, `bclr`, `bclri`, `binsl`, `binsli`, `binsr`, `binsri`, `bmnz`, `bmnzi`, `bmz`, `bmzi`, `bneg`, `bnegi`, `bnz`, `bsel`, `bseli`, `bset`, `bseti`, `bz`, `ceq`, `ceqi`, `cle_s/u`, `clei_s/u`, `clt_s/u`, and `clti_s/u`.
- Complete scalar/control and memory-like wrappers visible here include `__msa_cfcmsa`, `__msa_ctcmsa`, signed and unsigned `copy_*`, lane `insert_*`, `insve_*`, immediate loads `ldi_*`, and memory loads `ld_*`.
- Complete arithmetic, dot-product, and rearrangement families visible here include `div_s/u`, `dotp_s/u`, `dpadd_s/u`, `dpsub_s/u`, `hadd_s/u`, `hsub_s/u`, `ilvev`, `ilvl`, `ilvod`, `ilvr`, `madd_q`, `maddr_q`, `maddv`, `max_a/s/u`, `maxi_s/u`, `min_a`, and `min_s` through word lanes.
- Floating-point wrappers visible here cover `fadd`, floating compare predicates (`fcaf`, `fceq`, `fcle`, `fclt`, `fcne`, `fcor`, `fcueq`, `fcule`, `fcult`, `fcun`, `fcune`, plus signaling `fs*` variants), `fclass`, `fdiv`, `fexdo_w`, `fexp2`, `fexupl_d`, `fexupr_d`, integer/float conversions (`ffint`, `ffql`, `ffqr`, `ftint`, `ftq`, `ftrunc`), `fill`, `flog2`, `fmadd`, `fmsub`, `fmax`, `fmin`, `fmul`, `frint`, `frcp`, `frsqrt`, `fsqrt`, and `fsub`.

## Control Flow

There is almost no algorithmic branching in this chunk. The module is a large one-to-one wrapper layer:

1. Public callers enter an unsafe `__msa_*` function.
2. The wrapper relies on the caller satisfying `#[target_feature(enable = "msa")]` requirements.
3. Const-generic immediate wrappers validate compile-time immediates with `static_assert_uimm_bits!` or `static_assert_simm_bits!`.
4. The wrapper calls the corresponding raw `msa_*` extern, sometimes using `mem::transmute` to adapt signedness or vector element type without changing the 128-bit register bits.
5. The LLVM MIPS intrinsic lowers to the actual MSA instruction; in tests, `assert_instr` checks the expected instruction spelling.

The only conditional compilation in this range is the test-only import and instruction assertions. The 16-bit floating-point forms are intentionally commented out rather than conditionally compiled.

## State And Data Flow

- The module owns no runtime state. Data flows from vector inputs to LLVM intrinsic calls and back as vector or scalar results.
- All vector values are 128-bit lane aggregates. Many wrappers transmute the second operand before calling the extern, mostly to satisfy a raw intrinsic signature while preserving identical register bits across signed and unsigned lane views.
- Comparison wrappers return signed integer vector masks (`v16i8`, `v8i16`, `v4i32`, `v2i64`) even for unsigned comparisons, matching the MSA mask convention.
- Branch-test style wrappers (`__msa_bnz_*` and `__msa_bz_*`) reduce vector predicates to `i32` status results.
- Control-register wrappers expose scalar state: `__msa_cfcmsa` reads an MSA control register selected by a 5-bit unsigned immediate, and `__msa_ctcmsa` writes a scalar `i32` value to one.
- Copy wrappers extract one lane as signed or unsigned scalar values; insert and insve wrappers write scalar or vector-lane data back into an existing vector.
- Load wrappers accept raw `*mut u8` pointers and signed offset immediates. They return typed vector values but do not express alignment, provenance, or memory validity in the type system.
- Immediate wrappers use const generics plus `#[rustc_legacy_const_generics(...)]`, so the logical immediate argument remains source-compatible with older intrinsic call syntax while being statically checked.

## Dependencies

- `types!` must be available from the surrounding `core_arch` infrastructure and must define the SIMD vector ABI representation used by Rust and LLVM.
- `crate::mem` supplies `mem::transmute`; correctness depends on the source and target vector types having the same size and ABI-compatible layout.
- `static_assert_uimm_bits!` and `static_assert_simm_bits!` are required from shared stdarch macro infrastructure for compile-time immediate range checking.
- Rust compiler support is required for `#[target_feature(enable = "msa")]`, `#[rustc_legacy_const_generics]`, unstable `stdarch_mips`, and the MIPS MSA LLVM intrinsic symbols.
- Test-only dependency: `stdarch_test::assert_instr` verifies generated instruction names when building the module tests.
- The file cites the MIPS SIMD Architecture reference manual as the semantic authority for instruction behavior.

## Risks And Edge Cases

- All public wrappers are unsafe. Calling them on a target without MSA support, or from code that has not satisfied target-feature requirements, is undefined or target-invalid behavior.
- The extern block uses `#[allow(improper_ctypes)]` for SIMD vector arguments. ABI mismatches between Rust vector types and LLVM intrinsic expectations would affect every wrapper.
- Heavy use of `mem::transmute` is bit-preserving but fragile if vector type definitions ever change size, alignment, or representation.
- Immediate range checks are distributed manually across wrappers. A wrong bit width, signedness, or legacy const-generic position would compile the wrong public contract for an instruction.
- Raw pointer load wrappers do not encode memory validity, alignment, mutability semantics, or offset safety. The `*mut u8` parameter is used even for loads.
- Integer division and remainder-like families visible in this chunk delegate semantics entirely to MSA/LLVM; edge cases such as division by zero or signed overflow are not guarded in Rust.
- Floating-point compare and conversion wrappers inherit MSA behavior for NaNs, signaling predicates, rounding modes, and control-register effects. The Rust wrapper layer does not document or enforce those details.
- Three 16-bit floating-point extern declarations and wrappers are commented out with `FIXME: 16-bit floats`. This leaves visible gaps around `fexdo_h`, `fexupl_w`, and `fexupr_w`.
- The source range ends in the documentation for `__msa_min_s_d`; a chunk-local parser must not treat that function as complete in this chunk.

## Unresolved Cross-Chunk References

- The implementation of `__msa_min_s_d` begins after line 6635 and belongs to the next chunk.
- The raw extern block declares many intrinsics whose public wrappers are outside this chunk, starting after the `min_s` family and continuing through remaining min/mod/move/multiply/pack/saturate/shift/store/subtract/shuffle/xor APIs.
- The test module starts much later in the file, outside this chunk, so runtime examples and expected values for these wrappers are not visible here.
- Macro definitions for `types!`, `static_assert_uimm_bits!`, `static_assert_simm_bits!`, and `simd_test` are external to this file and need separate research for their exact compile-time behavior.
- The commented 16-bit float support references an unresolved `f16x8` type and missing LLVM bindings; whether later chunks or other modules provide that type is not established by this range.
