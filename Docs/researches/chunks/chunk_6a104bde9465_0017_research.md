# Chunk Research: chunk_6a104bde9465_0017

Source: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 260396-277055

## Scope and Boundaries

This chunk covers a middle slice of the oversized ARM intrinsic metadata JSON. It begins inside the tail of a preceding `vpaddq_u32` entry, then contains 571 visible `name` fields from `vpaddq_u64` through `vreinterpret_p16_p8`. It also ends inside the `vreinterpret_p16_p8` entry, before that object is closed. Any exact per-entry count for the whole source object sequence therefore depends on adjacent chunks.

Every complete visible object follows the same schema:

- `SIMD_ISA`: always `Neon` in this chunk.
- `name`: C/ACLE-style intrinsic name.
- `arguments`: ordered signature strings.
- `return_type.value`: return type string.
- `Arguments_Preparation`: mapping from argument names, nested struct fields, or constants to architectural register lanes or immediate ranges.
- `Architectures`: one or more target gates, usually `v7`, `A32`, `A64`, or only `A64`.
- `instructions`: a list containing one instruction mnemonic for each intrinsic in this range.

## APIs and Intrinsic Families

The chunk is data, not executable code. The API surface it describes is a large run of NEON intrinsics:

- Pairwise arithmetic/reductions: `vpaddq_*`, `vpadds_f32`, `vpmax*`, `vpmaxnm*`, `vpmin*`, and `vpminnm*`, mapping to `ADDP`, `FADDP`, `FMAXP`, `FMAXNMP`, `SMAXP`, `UMAXP`, `FMINP`, `FMINNMP`, `SMINP`, and `UMINP`.
- Saturating absolute, add, subtract, negation: `vqabs*`, `vqadd*`, `vqsub*`, `vqneg*`, using signed `SQ*` and unsigned `UQ*` instruction variants.
- Saturating doubling multiply/accumulate/subtract families: `vqdmlal*`, `vqdmlsl*`, `vqdmulh*`, `vqrdmulh*`, `vqdmull*`, plus A64 scalar spellings such as `vqdmlalh_*`, `vqdmlals_*`, `vqdmulhh_*`, and `vqdmulhs_*`.
- Rounded saturating multiply-add/subtract families: `vqrdmlah*` and `vqrdmlsh*`, including scalar, vector, lane, laneq, and q-vector variants.
- Saturating shift and narrowing families: `vqrshl*`, `vqrshrn*`, `vqrshrun*`, `vqshl*`, `vqshlu*`, `vqshrn*`, and `vqshrun*`. Constant forms encode immediate ranges in `Arguments_Preparation.n`.
- Table lookup/extension: `vqtbl{1..4}*` and `vqtbx{1..4}*` over `p8`, `s8`, and `u8`, with multi-register table operands represented as `t.val[0]`, `t.val[1]`, etc.
- Rounded add high narrow: `vraddhn*` and `vraddhn_high*`.
- Bit/crypto-related singletons: `vrax1q_u64` and `vrbit*`.
- Reciprocal estimate/step/exponent: `vrecpe*`, `vrecps*`, `vrecpx*`, including float16/float32/float64, vector, q-vector, and scalar forms.
- Reinterpret casts: `vreinterpret_f16_*`, `vreinterpret_f32_*`, `vreinterpret_f64_*`, and the visible beginning of `vreinterpret_p16_*`. These map to `NOP` and rely on type/register metadata rather than a real instruction.

## Control Flow

There is no runtime control flow in this JSON chunk. Downstream code likely iterates the top-level array and branches by fields such as `name`, `Architectures`, `arguments`, `return_type`, and `instructions`.

The implicit control flow for consumers is:

1. Read each intrinsic object in array order.
2. Parse argument names and types from the signature strings.
3. Use `Arguments_Preparation` to bind each argument, lane constant, scalar, vector, or aggregate field to the expected ARM register class or immediate range.
4. Gate generation or tests using the `Architectures` array.
5. Emit or validate the named intrinsic against the single listed instruction mnemonic.

## State and Data Shape

The state encoded here is static intrinsic metadata. Important stateful relationships include:

- Vector width suffixes drive both Rust/C type names and register classes: examples include `.8B`, `.16B`, `.4H`, `.8H`, `.2S`, `.4S`, `.1D`, and `.2D`.
- Scalar variants use `Bn`, `Hn`, `Sn`, `Dn`, and destination-like `Sd`/`Dd` register names.
- Accumulate and high-narrow forms often bind an input/result accumulator to `Vd.*` via argument `a` or `r`, which is semantically different from plain source-only operands.
- Lane forms include `const int lane` with explicit `minimum`/`maximum`, commonly `0..3` for 4H/4S source lanes, `0..7` for 8H laneq forms, and `0..1` or `0..3` for S-lane forms.
- Immediate shift/narrow forms include `const int n` with element-size-dependent ranges. Narrowing right shifts commonly use `1..8`, `1..16`, or `1..32`; left shifts use `0..7`, `0..15`, `0..31`, or `0..63`.
- Table lookup aggregate operands use dotted keys such as `t.val[0]`; consumers must not assume `Arguments_Preparation` keys are only simple argument names.

## Dependencies

This chunk depends on shared conventions established outside the visible lines:

- The enclosing file must remain valid JSON array syntax. The line range itself is not standalone JSON because both boundaries cut through objects.
- Type names such as `int16x8_t`, `uint8x16x4_t`, `poly8x16_t`, `float16_t`, and `float64x2_t` must be understood by the stdarch generation pipeline.
- Architecture labels `v7`, `A32`, and `A64` must match the rest of the file and any generator-side feature mapping.
- Instruction mnemonics must be recognized by any generator/test logic that maps ACLE intrinsics to ARM instructions.
- `NOP` in reinterpret intrinsics depends on downstream handling as a bitcast or no-op conversion, not as an emitted assembly operation.

## Risks

- Boundary risk: this chunk starts after a `name` line for `vpaddq_u32` and ends before `vreinterpret_p16_p8` closes. Merged analysis must reconcile those partial entries with neighboring chunks.
- Register metadata is dense and easy to misinterpret. Destination/accumulator arguments are represented with `Vd.*`, `Sd`, or `Dd`, while ordinary operands use `Vn.*`/`Vm.*`; consumers that treat all arguments as independent sources may generate wrong forms.
- Lane and immediate constraints are correctness-critical. Losing `minimum`/`maximum` metadata would allow invalid constants for lane, laneq, shift, and narrowing intrinsics.
- Architecture gating is mixed even within one family. Many base vector forms are `v7`/`A32`/`A64`, but high-half, scalar, laneq, float64, `RAX1`, `TBL`/`TBX`, and several q/scalar forms are `A64` only.
- Reinterpret entries use `Arguments_Preparation` registers keyed by the input argument but often with destination-style `Vd.*` registers. A simple source-register interpretation may be misleading unless the generator already treats `NOP` reinterprets specially.
- Table lookup entries require aggregate register sequences (`Vn`, `Vn+1`, `Vn+2`, `Vn+3`). A parser that does not support dotted keys or plus-offset register notation will mishandle `vqtbl*` and `vqtbx*`.

## Unresolved Cross-Chunk References

- The previous chunk contains the beginning of the first partial entry visible here, likely `vpaddq_u32`, including its `SIMD_ISA` and `name`.
- The next chunk contains the remainder of `vreinterpret_p16_p8` and subsequent `vreinterpret` families.
- Any final per-file report should compare this run with adjacent `vp*`, `vq*`, `vr*`, and `vreinterpret*` chunks for naming consistency, especially around architecture availability and immediate range patterns.
- The generator code that consumes `arm_intrinsics.json` is outside this chunk; this report infers expected behavior from the schema but does not verify the implementation.
