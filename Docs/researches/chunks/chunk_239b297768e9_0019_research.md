# Chunk Research: chunk_239b297768e9_0019

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 294012-310240

## Scope

This chunk is a middle slice of the large ARM intrinsics metadata JSON used by Rust `stdarch`. It is not a standalone JSON document: it starts inside the `Architectures`/`instructions` tail of `vshlq_s64` and ends at the first two fields of `vsubl_s16`.

The visible complete records are all `SIMD_ISA: "Neon"` entries. They cover 481 visible `name` fields, including the tail of vector shifts, shift-right/narrow, shift-left/right-insert, SM3/SM4 crypto helpers, saturating unsigned add, square root, shift-right-accumulate, a large block of store intrinsics (`vst1*` through `vst4q*` plus `vstl1*` and `vstrq_p128`), and the beginning of subtract/narrow/widening-subtract families.

## APIs And Data Defined

Each record declares a C/Arm intrinsic signature and enough metadata for Rust-side verification/test tooling:

- `SIMD_ISA` selects the family; every complete record in this chunk is `Neon`.
- `name` is the intrinsic API name, for example `vshlq_s8`, `vshrn_high_n_s16`, `vsm3tt1aq_u32`, `vst1q_u8_x4`, `vsubhn_u64`, and `vsubl_high_u8`.
- `arguments` gives C-style argument declarations, including vector values, pointer destinations, structure wrappers such as `uint8x16x4_t val`, existing low-half accumulators such as `int8x8_t r`, and immediate arguments such as `const int n`, `const int lane`, or `const int imm2`.
- `return_type.value` gives the C return type. Most arithmetic/vector transform intrinsics return vector or scalar values; all store records return `void`.
- `Arguments_Preparation` maps argument names, or nested store fields like `val.val[0]`, to architectural register operands such as `Vn.8H`, `Vm.4S`, `Vd.8B`, `Vt.16B`, `Vt2.4H`, `Xn`, `Dn`, `Dm`, `Hn`, and `Qt`. Immediate metadata is represented as inclusive `minimum`/`maximum` bounds.
- `Architectures` records target tags such as `v7`, `A32`, and `A64`; some entries are A64-only or A32/A64-only.
- `instructions` lists the expected assembly mnemonic or mnemonic family, usually one nested single-string list.

Major complete API families visible in the chunk:

- Shift and narrow: `vshr_n_*`, `vshrd_n_*`, `vshrq_n_*`, `vshrn_n_*`, and A64-only high-half `vshrn_high_n_*`, mapping to `SSHR`, `USHR`, `SHR`, `SHRN`, and `SHRN2`.
- Shift-insert and shift-right-insert: `vsli_n_*`, `vslid_n_*`, `vsliq_n_*`, `vsri_n_*`, `vsrid_n_*`, and `vsriq_n_*`, including polynomial, signed, and unsigned variants mapped to `SLI` or `SRI`.
- SM3/SM4 crypto: `vsm3partw1q_u32`, `vsm3partw2q_u32`, `vsm3ss1q_u32`, `vsm3tt{1,2}{a,b}q_u32`, `vsm4ekeyq_u32`, and `vsm4eq_u32`, all A64-only.
- Saturating unsigned add: `vsqadd_*`, scalar-shaped `vsqaddb_u8`, `vsqaddh_u16`, `vsqadds_u32`, `vsqaddd_u64`, and vector `vsqaddq_*`, mapped to `USQADD`.
- Floating square root: scalar/vector `vsqrt*_f16`, `vsqrt*_f32`, and `vsqrt*_f64`, mapped to `FSQRT`.
- Shift-right-accumulate: `vsra_n_*`, `vsrad_n_*`, and `vsraq_n_*`, mapped to signed or unsigned `SSRA`/`USRA`.
- Stores: 142 `vst1*` records, 56 each of `vst2*`, `vst3*`, and `vst4*`; these cover normal stores, `_x2/_x3/_x4` multi-register stores, lane stores, scalar width families, polynomial types, `q` forms, and `mf8` special entries. The visible store instruction mnemonics are mainly `ST1`, `ST2`, `ST3`, and `ST4`, with A64-only fallbacks/special cases such as some `f64` structure stores using `ST1`.
- Subtract: `vsub_*`, scalar-shaped `vsubd_*` and `vsubh_f16`, high/narrow `vsubhn_high_*`, normal narrow `vsubhn_*`, and high widening `vsubl_high_*`, mapped to `SUB`, `FSUB`, `SUBHN`, `SUBHN2`, `SSUBL2`, and `USUBL2`.

## Control Flow

The chunk has no runtime control flow by itself. Its control-flow effect is through consumers that parse the JSON and generate or verify tests/signatures.

The visible consumer flow in `stdarch` is:

1. `crates/intrinsic-test/src/arm/json_parser.rs` deserializes the full JSON into `JsonIntrinsic` with `serde(deny_unknown_fields)`.
2. `get_neon_intrinsics` filters records to `SIMD_ISA == "Neon"` and converts each JSON record to an `Intrinsic<ArmIntrinsicType>`.
3. `json_to_intrinsic` parses `return_type.value` and each C-style argument, removes matching `Arguments_Preparation` metadata by argument name, converts immediate metadata into `Constraint::Equal` or `Constraint::Range`, and carries `Architectures` through as `arch_tags`.
4. `ci/intrinsic-test.sh` runs the `intrinsic-test` binary against `intrinsics_data/arm_intrinsics.json` for non-x86 targets.
5. `crates/stdarch-verify/tests/arm.rs` also includes this JSON and compares documented signatures against Rust intrinsic declarations.

The `instructions` field is deserialized but ignored by `intrinsic-test`'s `JsonIntrinsic` conversion in the visible parser. It is still part of the schema and remains relevant to documentation/verifier expectations.

## State And Data Effects

This chunk is immutable metadata. It does not read or write program state directly.

State affected indirectly:

- Signature verification depends on exact `name`, argument, return type, and architecture-tag data.
- Immediate constraints come from `Arguments_Preparation` ranges. Examples include shift counts such as `n` ranges based on element width, lane indices for `vst*_lane_*`, and SM3 `imm2` constrained to `0..=3`.
- Store entries model memory side effects through pointer arguments assigned to `Xn` and value operands assigned to `Vt`, `Vt2`, `Vt3`, or `Vt4`. The JSON itself does not encode aliasing, alignment, post-indexing, or memory-order behavior.
- High-half/narrowing forms model dependency on an existing low-half result operand `r`, usually in `Vd` lanes, while source vectors use `Vn`/`Vm`.
- Architecture tags gate which targets should expose or validate an intrinsic. A64-only records such as `vshrn_high_n_*`, SM3/SM4, many `f64` forms, and high widening/narrowing operations must not be treated as available on all Arm targets.

## Dependencies

- The full file must remain valid JSON array syntax; this line slice alone is structurally incomplete at both boundaries.
- `sources/rust/library/stdarch/vendor.yml` lists `intrinsics_data/arm_intrinsics.json` as vendored data.
- `sources/rust/library/stdarch/crates/intrinsic-test/src/arm/json_parser.rs` depends on exact field names including `SIMD_ISA`, `Arguments_Preparation`, `Architectures`, and `instructions`; unknown fields are rejected by serde.
- `sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs` includes the same JSON for signature verification.
- `sources/rust/library/stdarch/ci/intrinsic-test.sh` invokes the intrinsic-test binary with this JSON for Arm-like targets.
- Type parsing depends on `ArmIntrinsicType::from_c`, so C type strings such as `poly128_t`, `mfloat8x8x4_t`, `float16x4_t`, and `uint64x2x4_t` must match the parser's known type vocabulary.
- Immediate range conversion depends on `Arguments_Preparation` using only `minimum` and `maximum` numeric keys for immediates.

## Risks And Invariants

- Boundary risk: line 294012 starts inside `vshlq_s64`, so chunk-local tooling cannot validate that object without previous lines. Line 310240 ends at the `name` of `vsubl_s16`, so that object's arguments, return type, registers, architectures, and instruction are in the next chunk.
- Schema rigidity is high. Because the parser uses `deny_unknown_fields`, spelling or casing changes to metadata keys can fail deserialization for the whole JSON file.
- Argument metadata must match parsed argument names. If an entry uses `val.val[0]` metadata for a structured value or `lane`/`n`/`imm2` metadata for immediates, consumers only apply constraints when names align with parsed arguments or expected nested metadata handling.
- Immediate ranges are semantic test constraints. Off-by-one errors in `n`, `lane`, or `imm2` bounds would generate incorrect accepted/rejected test cases.
- Architecture tags are part of the public availability contract. Marking an A64-only intrinsic as `v7`/`A32`, or dropping `A64` from a portable vector form, can create false positives or missing tests.
- Store-family records are highly repetitive and easy to corrupt by copy/paste. The number of `val.val[N]` operands, register lane suffixes, and instruction mnemonic must agree with the tuple arity, element width, and `q`/non-`q` form.
- Some apparent irregularities are intentional and should be checked against Arm documentation before editing, for example A64-only `f64` store forms, `vstrq_p128` using `STR`, and some `vst2_f64`/similar structure forms listing `ST1` rather than the family mnemonic.
- The `instructions` array is not used by the visible intrinsic-test conversion, so a mnemonic error may not be caught by that path even while signature tests pass.
- High-half forms (`*_high_*`, `*2` mnemonics) rely on the `r` operand preserving and combining with the lower half; replacing them with normal narrow/widen records would change semantics despite similar source types.

## Unresolved Cross-Chunk References

- The previous chunk contains the start of `vshlq_s64`, including its `SIMD_ISA`, `name`, `arguments`, `return_type`, and register metadata. This chunk only sees its architecture tail and `SSHL` instruction.
- The next chunk contains the rest of `vsubl_s16` and likely the remaining `vsubl_*`, `vsubq_*`, and subsequent Neon records.
- The authoritative origin of `arm_intrinsics.json` and any sync process from Arm's published intrinsic database are outside this slice; this chunk cannot determine whether a suspicious instruction mnemonic is generated or hand-maintained.
- Rust intrinsic implementations under `crates/core_arch` are outside this requested range, so this report cannot verify that every visible JSON `name` has a matching Rust API.
- Runtime generated tests and verifier skip lists are outside this chunk; entries that are intentionally missing tests or excluded from verification require cross-file confirmation.
