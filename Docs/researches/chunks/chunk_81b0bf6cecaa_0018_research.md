# Chunk Research: chunk_81b0bf6cecaa_0018

Source: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 277056-294011

## Scope

This chunk is a contiguous section of the generated Arm intrinsic metadata JSON used by Rust `stdarch`. It contains Neon intrinsic records encoded as JSON objects with fields such as `SIMD_ISA`, `name`, `arguments`, `return_type`, `Arguments_Preparation`, `Architectures`, and `instructions`.

The requested range starts inside the tail of the preceding `vreinterpret_p16_p8` object and ends inside the `vshlq_s64` object. Within the line range there are 647 visible `name` fields, of which 646 complete intrinsic objects end by line 294011; `vshlq_s64` is visible but its object continues into the next chunk.

The visible API families are:

- `vreinterpret_*`: 137 non-`q` bitcast/reinterpret intrinsics.
- `vreinterpretq_*`: 206 128-bit vector bitcast/reinterpret intrinsics.
- `vrev*`: 38 byte/halfword/word reverse intrinsics.
- `vrhadd*`: 12 rounded halving add intrinsics.
- `vrnd*`: 66 floating-point rounding intrinsics.
- `vrsh*`: 48 rounded shift and rounded shift-narrow intrinsics.
- `vrsqrt*`: 20 reciprocal square-root estimate/step intrinsics.
- `vrsra*`: 18 rounded shift-right-and-accumulate intrinsics.
- `vrsubhn*`: 12 rounded subtract-high-narrow intrinsics.
- `vscale*`: 5 floating-point scale intrinsics.
- `vset_lane*` and `vsetq_lane*`: 28 scalar lane insertion intrinsics.
- `vsha*`: 14 SHA1/SHA256/SHA512 crypto helper intrinsics.
- `vshl*`: 43 visible shift-left intrinsics, ending in the partial `vshlq_s64` object.

## APIs And Metadata Surface

Every complete visible entry describes one public intrinsic name and maps it to a Neon instruction mnemonic plus argument/register metadata. The chunk does not define Rust functions directly; it is source data consumed by generators that build architecture-specific intrinsic declarations, documentation, tests, or lowering tables.

The `vreinterpret*` and `vreinterpretq*` records form a large bitcast matrix across float, signed integer, unsigned integer, and polynomial vector types. Their instruction list is `NOP`, which encodes that these APIs are semantic reinterpretations rather than computational instructions. The `Arguments_Preparation` field still records the input vector shape, for example `Vd.4H`, `Vd.2S`, `Vd.1D`, `Vd.8B`, and their `q`-width equivalents.

The `vrev16`, `vrev32`, and `vrev64` families map single vector arguments named `vec` to `REV16`, `REV32`, or `REV64`. They cover signed, unsigned, polynomial, and floating vector element shapes where valid.

The arithmetic and shift families use operand names that mirror instruction encodings:

- `vrhadd_*` and `vrhaddq_*` take two vectors `a` and `b`, returning the same vector type. Signed variants map to `SRHADD`; unsigned variants map to `URHADD`.
- `vrshl_*`, `vrshlq_*`, and scalar `vrshld_*` take a value vector/scalar and signed shift-count vector/scalar. Signed variants map to `SRSHL`; unsigned variants map to `URSHL`.
- `vrshr_n_*`, `vrshrq_n_*`, `vrshrd_n_*`, `vrshrn_n_*`, and `vrshrn_high_n_*` introduce immediate `const int n` arguments with per-element-width minimum/maximum bounds. Narrowing variants map to `RSHRN` or `RSHRN2`.
- `vrsra_n_*`, `vrsraq_n_*`, and `vrsrad_n_*` combine accumulator-like destination operands with rounded right-shifted source operands, mapping signed forms to `SRSRA` and unsigned forms to `URSRA`.
- `vrsubhn_*` and `vrsubhn_high_*` narrow rounded high halves of subtract results, using `RSUBHN` or `RSUBHN2`.
- `vshl_n_*`, `vshlq_n_*`, `vshld_n_*`, and visible variable-shift `vshl*` entries map to `SHL`, `SSHL`, or related shift-left encodings depending on immediate versus per-lane shift count and signedness.

The floating-point rounding block maps `vrnd*` names to AArch64/AArch32 Neon `FRINT*` instructions. It includes vector, scalar, half-precision scalar (`Hn`), single scalar (`Sn`), double scalar (`Dn`), and `q` forms. The visible instruction mnemonics include `FRINT32X`, `FRINT32Z`, `FRINT64X`, `FRINT64Z`, `FRINTA`, `FRINTI`, `FRINTM`, `FRINTN`, `FRINTP`, `FRINTX`, and `FRINTZ`.

The reciprocal square-root records cover estimates and Newton-step helpers: `FRSQRTE`, `URSQRTE`, and `FRSQRTS`, with scalar and vector variants over f16/f32/f64 and unsigned u32 estimate forms.

The `vscale*` records are A64-only `FSCALE` vector intrinsics over f16/f32/f64 vector widths with integer scale operands of matching lane width.

The `vset_lane_*` and `vsetq_lane_*` records insert scalar `a` into vector `v` at immediate `lane`. Lane bounds are explicitly encoded in `Arguments_Preparation`, for example 0..7 for 8-lane halfword vectors and 0..15 for 16-lane byte vectors. Most map to `MOV`.

The SHA records map SHA round and schedule helper intrinsics to `SHA1C`, `SHA1H`, `SHA1M`, `SHA1P`, `SHA1SU0`, `SHA1SU1`, `SHA256H`, `SHA256H2`, `SHA256SU0`, `SHA256SU1`, `SHA512H`, `SHA512H2`, `SHA512SU0`, and `SHA512SU1`. SHA512 entries are A64-only; SHA1/SHA256 entries are visible for A32 and A64.

## Control Flow

There is no executable control flow in this JSON chunk. The effective control flow is generator-driven:

1. A consumer parses each object in the top-level JSON array.
2. It reads `name`, `arguments`, and `return_type` to construct an intrinsic API signature.
3. It reads `Arguments_Preparation` to validate register classes, element arrangements, scalar register forms, and immediate bounds.
4. It reads `Architectures` to gate generated APIs and tests by `v7`, `A32`, and/or `A64`.
5. It reads `instructions` to map each API to one or more backend instruction mnemonics or to `NOP` for pure reinterprets.

The order of records groups related overload families contiguously. Consumers that assume complete JSON objects must include context outside this requested range because both boundaries cut through objects.

## State

The chunk is declarative state, not mutable runtime state. Important state encoded in the records includes:

- Intrinsic identity: stable C/ACLE-style names such as `vreinterpretq_u8_s64`, `vrshrn_high_n_u32`, and `vsha256hq_u32`.
- Type state: vector/scalar argument and return types, including `float16_t`, `float32_t`, `float64_t`, integer vectors, unsigned vectors, and polynomial vectors.
- Register-shape state: architectural operand placements such as `Vn.8H`, `Vm.4S`, `Vd.2D`, `Qd`, `Qn`, `Sn`, `Dn`, `Hn`, `Rn`, and a few special notations like `32(Vd)`.
- Immediate constraint state: `const int n` and `const int lane` arguments carry minimum and maximum bounds that depend on element width and vector length.
- Availability state: `Architectures` varies across entries. Many integer/vector operations include `v7`, `A32`, and `A64`; many f64, scalar, SHA512, `FSCALE`, and FRINT32/64 forms are A64-only; some f16/f32 vector rounding and lane operations are A32/A64 without `v7`.
- Instruction mapping state: instruction mnemonics distinguish semantic families and signedness, for example `SRSHL` versus `URSHL`, `SRSRA` versus `URSRA`, `SRHADD` versus `URHADD`, and `FRSQRTE` versus `URSQRTE`.

## Dependencies

This chunk depends on the surrounding top-level JSON array in `arm_intrinsics.json`; by itself it is not a valid standalone JSON document because the requested range starts and ends inside objects.

External consumers are expected to understand the schema used across this file:

- `SIMD_ISA: "Neon"` classifies every visible complete object in this range.
- `arguments` is an ordered list of source-level typed parameters.
- `return_type.value` is the source-level return type.
- `Arguments_Preparation` maps parameter names to register classes or immediate bounds.
- `Architectures` is used for feature/target gating.
- `instructions` contains the backend instruction mnemonic sequence, represented as nested arrays.

The meaning of ACLE type names, Neon register arrangement strings, instruction mnemonics, and architecture tags depends on generator code and Arm architecture documentation outside this chunk. Rust-side type definitions, target-feature attributes, intrinsic declarations, and tests are generated or validated elsewhere in `stdarch`.

## Risks

- Boundary truncation is the main local risk. The first visible lines are only the tail of `vreinterpret_p16_p8`, and the final visible object `vshlq_s64` is incomplete at line 294011.
- `NOP` in the reinterpret block must be understood as a no-instruction bitcast. A consumer treating it as an emitted assembly mnemonic would generate incorrect code.
- Immediate bounds are part of the API contract. Incorrectly dropping `minimum`/`maximum` for `n` or `lane` would allow invalid compile-time constants or reject valid ones.
- Architecture gating is mixed at fine granularity. Assuming the whole range is uniformly `v7`/`A32`/`A64` would expose A64-only APIs on unsupported targets or hide valid A32/A64 forms.
- Register notation is not uniform. Consumers must handle vector arrangements, scalar FP registers, general register placeholders, `Qd`/`Qn`, and special forms such as `32(Vd)`.
- Signedness often changes only the instruction mnemonic or shift-count type. Similar names such as `vrshl_s32` and `vrshl_u32` should not be mechanically merged without preserving `SRSHL` versus `URSHL` semantics.
- SHA argument names encode algorithm state roles, not generic operand names. Reordering based only on type similarity would break instruction operand mapping.

## Unresolved Cross-Chunk References

- The full `vreinterpret_p16_p8` object starts before line 277056; this chunk sees only its architecture and `NOP` instruction tail.
- The `vshlq_s64` object continues after line 294011; its architecture list and instruction mapping are not complete inside the requested range.
- Additional `vshlq_*` variable-shift entries after `vshlq_s64` likely continue in the next chunk, so this chunk does not cover the whole `vshlq` family.
- The generator code that consumes this schema is outside the chunk; exact Rust emission, feature names, validation diagnostics, and test behavior require cross-file analysis.
- The top-level JSON delimiters and adjacent objects are outside the requested range, so standalone parsing must be done with the full source file rather than this excerpt.
