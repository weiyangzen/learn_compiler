# Chunk Research: chunk_b2b86224e3c6_0013

Source: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 193647-210627

## Scope

This chunk is a JSON data slice from the oversized ARM intrinsics metadata file. It contains 622 visible `"name"` entries: 47 SVE entries and 575 Neon entries. The chunk begins inside the previous SVE `svzip1[_s32]` record's instruction tail, then contains complete SVE `svzip1`/`svzip2` records, then a large contiguous Neon alphabetical range from `vaba_s16` through the start of `vcmla_rot180_laneq_f16`.

The slice ends mid-record. `vcmla_rot180_laneq_f16` is visible only through the beginning of its `arguments` array, so its return type, preparation, architecture, and instruction metadata must be resolved in the next chunk.

## APIs Covered

SVE ZIP APIs:

- `svzip1[_s64]`, `svzip1[_s8]`, `svzip1[_u16]`, `svzip1[_u32]`, `svzip1[_u64]`, `svzip1[_u8]`
- `svzip1_b16`, `svzip1_b32`, `svzip1_b64`, `svzip1_b8`
- `svzip1q[_f16]`, `svzip1q[_f32]`, `svzip1q[_f64]`, signed integer `q` forms, and unsigned integer `q` forms
- `svzip2` equivalents for floating, signed, unsigned, boolean, and `q` forms

Neon absolute difference and absolute value APIs:

- `vaba_*`, `vabaq_*` accumulating absolute difference forms mapping to `SABA`/`UABA`
- `vabal_*`, `vabal_high_*` widening accumulating absolute difference forms mapping to `SABAL`/`UABAL` and high-half `SABAL2`/`UABAL2`
- `vabd_*`, `vabdq_*`, scalar `vabdd_f64`, `vabdh_f16`, `vabds_f32`
- `vabdl_*`, `vabdl_high_*` widening absolute difference forms mapping to `SABDL`/`UABDL` and `SABDL2`/`UABDL2`
- `vabs_*`, `vabsq_*`, scalar `vabsd_s64`, `vabsh_f16`

Neon add and horizontal-add APIs:

- `vadd_*`, `vaddq_*`, scalar `vaddd_*`, `vaddh_f16`
- Polynomial add forms map to `EOR`, not `ADD`
- `vaddhn_*`, `vaddhn_high_*` narrowing add forms
- `vaddl_*`, `vaddl_high_*` widening add forms
- `vaddlv_*`, `vaddlvq_*`, `vaddv_*`, `vaddvq_*` across-lane and pairwise reductions
- `vaddw_*`, `vaddw_high_*` widening add-with-wide-accumulator forms

Neon crypto, min/max, bitwise, and select APIs:

- AES round helpers: `vaesdq_u8`, `vaeseq_u8`, `vaesimcq_u8`, `vaesmcq_u8`
- Floating absolute min/max: `vamax_*`, `vamaxq_*`, `vamin_*`, `vaminq_*`
- Bitwise AND: `vand_*`, `vandq_*`
- Boolean combine: `vbcaxq_*`
- Bit clear: `vbic_*`, `vbicq_*`
- Bit select: `vbsl_*`, `vbslq_*`, covering float, polynomial, signed, and unsigned return types

Neon complex and comparison APIs:

- Complex add rotations: `vcadd_rot90_*`, `vcadd_rot270_*`, plus `q` forms
- Absolute compare families: `vcage*`, `vcagt*`, `vcale*`, `vcalt*`
- Equality compare families: `vceq*` and compare-to-zero `vceqz*`
- Greater/equal and greater-than families: `vcge*`, `vcgez*`, `vcgt*`, `vcgtz*`
- Less/equal and less-than families: `vcle*`, `vclez*`, `vclt*`, `vcltz*`
- Count leading sign/zero bits: `vcls*`, `vclz*`
- Complex multiply-accumulate start: `vcmla_f16`, `vcmla_f32`, lane and laneq variants, and `vcmla_rot180_*` through the partial `vcmla_rot180_laneq_f16`

## Control Flow

There is no executable control flow in this chunk. Each top-level object is a declarative intrinsic record with the same general schema:

- `SIMD_ISA`
- `name`
- `arguments`
- `return_type`
- `Arguments_Preparation`
- `Architectures`
- `instructions`

Downstream control flow is implied by consumers of this JSON: a generator can iterate entries, map `name` plus argument and return types to Rust/C intrinsic signatures, use `Arguments_Preparation` to choose register classes and lane constraints, gate APIs by `Architectures`, and map each API to the listed instruction mnemonic sequence.

## State And Data Model

The chunk has no mutable runtime state. The important state is metadata state:

- SVE records use scalable vector types such as `svint64_t`, `svuint16_t`, `svbool_t`, `svfloat32_t`, and map operands to `Zop1.*`/`Zop2.*` register preparations. The suffix in the register class (`B`, `H`, `S`, `D`, `Q`) encodes element width.
- Neon records use fixed-width vector, scalar, polynomial, and floating types such as `int16x4_t`, `uint8x16_t`, `poly64x1_t`, `float16x8_t`, `float64_t`, and `uint32_t`.
- Return metadata is always represented as an object with a `value` field when the complete record is visible.
- Operand mapping commonly uses `Vn`, `Vm`, and destination/accumulator `Vd`; scalar forms use `Dn`/`Dm`, `Sn`/`Sm`, or `Hn`/`Hm`.
- Lane forms include integer bounds in `Arguments_Preparation.lane`. Visible bounds include `0..1` for `f16` lane forms, `0..0` for some two-lane `f32` forms, and `0..1` for `laneq_f32` forms.

Architecture coverage is mixed:

- SVE ZIP records are A64-only.
- Many base Neon integer and 32-bit float vector records include `v7`, `A32`, and `A64`.
- Many scalar, 64-bit float, compare-to-zero, AES, and complex arithmetic records are limited to `A32`/`A64` or A64-only depending on type and instruction form.
- Within this slice, visible architecture tags appear 249 times for `v7`, 313 times for `A32`, and 621 times for `A64`; the count is lower than visible names because the last record is incomplete in this chunk.

## Dependencies

This metadata depends on the ARM intrinsic schema used by `stdarch` generation and on the surrounding file for complete JSON validity. Important external concepts embedded in the data are:

- ARM SVE and Neon type naming conventions.
- ARM instruction mnemonics such as `ZIP1`, `ZIP2`, `SABA`, `UABA`, `FABD`, `FABS`, `ADD`, `EOR`, `AESD`, `AESE`, `AESIMC`, `AESMC`, `FCADD`, `CMEQ`, `FCMGE`, `FCMGT`, `CLS`, `CLZ`, and `FCMLA`.
- Register preparation conventions such as `Vn.8B`, `Vm.4S`, `Vd.2D`, `Zop1.S`, and scalar `Dn`/`Sm`/`Hn`.
- Immediate validation rules for lane arguments.

## Risks

- Boundary risk: the chunk begins and ends inside records. A per-file report or parser must merge adjacent chunks to avoid treating the leading instruction tail or trailing partial `vcmla_rot180_laneq_f16` as standalone complete records.
- Type-to-register risk: some polynomial and bit-select APIs intentionally use byte register preparations even when the logical types are `poly16`, `poly64`, floats, signed integers, or unsigned integers. Consumers must not infer register shape only from the high-level type string.
- Mnemonic mismatch risk: polynomial `vadd_p*` uses `EOR`, comparisons use signed/unsigned/floating variants (`CMGE` vs `CMHS`, `CMGT` vs `CMHI`, `FCM*`), and absolute comparisons use `FACGE`/`FACGT`. A generator that normalizes names too aggressively can select the wrong instruction.
- Architecture-gating risk: similar-looking APIs differ across `v7`, `A32`, and `A64`. Scalar `d`/`s`/`h` forms and many 64-bit float forms are not equivalent to the vector forms' architecture coverage.
- Lane-bound risk: lane and laneq forms encode different legal lane ranges, and `vcmla_laneq_f32` is unusual in this chunk because its `instructions` list contains `DUP` with an empty second string instead of a plain `FCMLA` entry. Consumers must preserve multi-step or anomalous instruction arrays.
- Return-mask risk: comparison APIs return unsigned integer mask types, not boolean types, including scalar masks such as `uint64_t` and vector masks such as `uint16x8_t`.

## Unresolved Cross-Chunk References

- The leading lines belong to the preceding `svzip1[_s32]` record, which starts before line 193647.
- The partial trailing `vcmla_rot180_laneq_f16` record continues after line 210627 and needs the next chunk for complete argument, return, register, architecture, and instruction data.
- The broader `vcmla_rot*` family continues after this chunk, so rotations other than the visible base and `rot180` forms should be reconciled with the following chunk.
- The source file's top-level JSON array delimiters and full schema context are outside this chunk.
