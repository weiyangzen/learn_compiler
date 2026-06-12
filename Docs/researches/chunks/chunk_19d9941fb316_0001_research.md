# Chunk Research: chunk_19d9941fb316_0001

Source path: `sources/rust/library/stdarch/crates/core_arch/src/hexagon/scalar.rs`
Line range: 1-7894

## Scope

This chunk is the opening and first major implementation slice of the Rust `core_arch::hexagon::scalar` module. It contains the module documentation for Hexagon scalar intrinsics, the non-snake-case allowance needed for Qualcomm Q6 naming, the test-only `stdarch_test::assert_instr` import, one large unsafe LLVM intrinsic declaration block, and the first 542 public Rust wrappers.

The chunk covers scalar non-HVX Hexagon operations across arithmetic, bitwise, predicate, comparison, packed 32/64-bit lane operations, floating-point conversion and comparison, and most of the signed/unsigned multiply and complex-multiply wrapper families. The requested range ends cleanly after `Q6_P_vcmpyracc_PP_sat`; the following lines continue the same `M2` `vcmpy*` multiply group.

## APIs And Data Defined

- Module-level API contract:
  - `#![allow(non_snake_case)]` preserves Hexagon intrinsic names such as `Q6_P_and_PP` and `Q6_p_and_pp`, where uppercase/lowercase letters encode register classes.
  - All public wrappers in this chunk are `#[unstable(feature = "stdarch_hexagon", issue = "151523")]`.
  - Wrappers are `pub unsafe fn`, usually `#[inline(always)]`, and mostly carry test-only `#[cfg_attr(test, assert_instr(...))]` instruction assertions.
- Private backend declarations:
  - Lines 37-1840 define `unsafe extern "unadjusted"` LLVM declarations with `#[link_name = "llvm.hexagon.*"]`.
  - This chunk declares 901 private `hexagon_*` functions and 901 matching `link_name` attributes.
  - Visible LLVM families include `A2`, `A4`, `A5`, `A6`, `A7`, `C2`, `C4`, `F2`, `M2`, `M4`, `M5`, `M6`, `M7`, `S2`, `S4`, `S5`, `S6`, `Y2`, `Y4`, `Y5`, and `Y6`. The largest visible groups are `M2` multiply/complex multiply, `S2` shift/bitfield support, `A2` arithmetic/vector-lane arithmetic, and `F2` floating point.
- Public wrapper families visible in this range:
  - `A2`/`A4` arithmetic and logic wrappers: abs, add/sub, min/max, neg/not, and/or/xor, saturation, combine/split, rounding, sign/zero extension, scalar and packed 16-bit/32-bit lane arithmetic.
  - Predicate and compare wrappers: `Q6_p_*` and `Q6_R_cmp_*` forms for scalar, pair, byte/halfword/word vector-lane compare, predicate boolean composition, mux, mask, `any8`/`all8`, fast-corner, bounds, and TLB match operations.
  - Floating-point wrappers: conversions among integer, unsigned integer, single-precision, double-precision, class tests, ordered/unordered comparisons, FP immediates, add/sub, min/max, multiply, and fused multiply-add/sub variants visible through the `F2` group.
  - Multiply wrappers: integer multiply, multiply-accumulate, multiply-negative-accumulate, high/low halfword selector variants (`RhRh`, `RhRl`, `RlRh`, `RlRl`), signed/unsigned forms, saturation, rounding, `s1` left-shifted variants, 32-bit-result `Q6_R_*` and 64-bit pair-result `Q6_P_*` forms.
  - Packed/vector-in-register multiply wrappers: `vmpy*`, `vrmpy*`, `vdmpy*`, and complex `cmpy*`/`vcmpy*` forms begin in this chunk and continue beyond it.
- Immediate operands:
  - 55 visible wrappers use `#[rustc_legacy_const_generics(...)]` to retain the old stdarch immediate argument position ABI.
  - 57 visible immediate checks call `static_assert_simm_bits!` or `static_assert_uimm_bits!`; these validate signed or unsigned immediate width at compile time before passing constants to LLVM intrinsics.

## Control Flow

There is almost no dynamic control flow in this chunk. Each public function is a thin, unsafe wrapper around exactly one private `hexagon_*` declaration. The normal flow is:

1. A Rust caller invokes a `Q6_*` wrapper from `core_arch::hexagon::scalar`.
2. If the wrapper has const immediates, compile-time static assertions validate the immediate bit width.
3. The wrapper directly calls the corresponding private `hexagon_*` LLVM intrinsic declaration.
4. LLVM lowers the intrinsic name from `#[link_name]` to the target Hexagon instruction selected by the backend.

The only conditional compilation visible in this chunk is test-only: `#[cfg(test)] use stdarch_test::assert_instr;` and `#[cfg_attr(test, assert_instr(...))]` attributes. There are no loops, branches, allocations, pattern matches, panics at runtime, or error-handling paths in the generated wrappers.

## State And Data Effects

- The Rust code itself stores no module-level mutable state and defines no structs, enums, constants, or statics in this chunk.
- Effects are entirely the effects of the selected Hexagon instruction:
  - Arithmetic wrappers compute register results, including saturating and rounding variants whose overflow and rounding behavior is defined by the architecture/LLVM intrinsic.
  - Accumulate and negative-accumulate wrappers take an accumulator argument (`rx`, `rxx`) and return the new accumulated value; no Rust-side mutation occurs.
  - Predicate wrappers return predicate encodings as `i32`, while 64-bit register-pair wrappers use `i64`. The module docs state that uppercase `P` means 64-bit pair and lowercase `p` means predicate, and this convention is part of the API.
  - Floating-point wrappers operate on `f32`/`f64` at the Rust boundary but may use Hexagon-specific conversion, classification, comparison, fixup, and fused arithmetic semantics.
- The immediate assertions are compile-time state constraints: invalid constants should fail to compile before codegen rather than producing an invalid intrinsic call.

## Dependencies

- `sources/rust/library/stdarch/crates/core_arch/src/hexagon/mod.rs` exposes this file as the unstable public `scalar` module.
- `sources/rust/library/stdarch/crates/core_arch/src/macros.rs` provides `static_assert_simm_bits!` and `static_assert_uimm_bits!`, which this chunk relies on for const-immediate validation.
- Tests depend on `stdarch_test::assert_instr` under `cfg(test)` to check expected assembly mnemonics.
- Correct operation depends on LLVM Hexagon backend support for every declared `llvm.hexagon.*` intrinsic and on the target being built for Hexagon with any required CPU or target feature flags.
- The API is part of the unstable `stdarch_hexagon` feature and depends on Rust accepting internal attributes used here, including `#[rustc_legacy_const_generics]` and `extern "unadjusted"`.
- The module documentation links the semantics to the Hexagon V68 Programmer's Reference Manual, but this chunk does not embed the instruction semantics beyond doc comments, operand names, and LLVM intrinsic names.

## Risks And Invariants

- Wrapper-to-intrinsic mapping must be exact. Most bodies are mechanically similar, so a swapped suffix such as `hh`/`hl`, `s0`/`s1`, signed/unsigned, rounded/unrounded, saturating/non-saturating, or accumulator/non-accumulator would compile but expose the wrong instruction.
- Public names encode ABI and semantics. Case is meaningful: `Q6_P_*` pair-register wrappers and `Q6_p_*` predicate wrappers are distinct APIs even when names differ only by case.
- Argument order is a major invariant. Several public wrappers use argument names such as `rt, rs` to match instruction syntax while calling backend declarations in that same order; "normalizing" argument order could silently reverse subtract, compare, min/max, shift, or multiply lane semantics.
- Immediate-width checks must match instruction encoding. Too-wide checks accept values LLVM cannot encode; too-narrow checks reject valid intrinsics. Signed and unsigned immediates are intentionally separated through `IS*` and `IU*` const parameters.
- `unsafe extern "unadjusted"` and scalar types (`i32`, `i64`, `f32`, `f64`) must match LLVM's expected intrinsic ABI. Any type mismatch can become undefined behavior or codegen failure.
- Many functions have identical `assert_instr` mnemonics but different variants in doc comments and intrinsic names. Instruction-assert tests may not distinguish all suffix-level semantic errors unless operands or generated assembly forms differ enough.
- This file is generated or table-like code. Manual edits carry high regression risk because local repetition makes copy/paste mistakes hard to see in review.
- No visible wrapper in this chunk has a `#[target_feature]` gate despite the module docs mentioning version-specific intrinsics. If later chunks add feature-gated wrappers, reviewers must verify whether any declarations or wrappers in this chunk also require gating.

## Unresolved Cross-Chunk References

- Lines after 7894 continue the `M2` complex/vector multiply group with `Q6_P_vcmpyi_PP_sat`, `Q6_P_vcmpyr_PP_sat`, shifted variants, and additional scalar operations. This chunk should not be treated as a complete multiply-section boundary.
- The `unsafe extern "unadjusted"` block is complete within this chunk, but many declared backend intrinsics are not wrapped until later chunks, including shift, bitfield, cache, DMA, rotate, v67/audio, and v68-era wrappers.
- Target-feature gating, if any, for architecture-version-specific intrinsics must be audited in later chunks; this chunk only includes the documentation reference to feature gates.
- The actual definitions of `assert_instr` behavior and the compiletest expectations are outside this file, so test coverage strength cannot be fully assessed from this chunk.
- LLVM lowering, operand encoding constraints beyond immediate bit width, and exact saturation/rounding/FP behavior remain external to this Rust wrapper layer.
