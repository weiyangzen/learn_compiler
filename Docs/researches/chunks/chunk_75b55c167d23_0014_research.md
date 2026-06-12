# Chunk Research: chunk_75b55c167d23_0014

Source path: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`
Line range: 210628-227203

## Scope and Boundaries

This chunk covers a contiguous slice of the Arm intrinsic metadata JSON. It is not a standalone JSON unit: line 210628 starts inside the argument list for `vcmla_rot180_laneq_f16`, whose `SIMD_ISA`, `name`, and first three arguments are in the previous chunk, and line 227203 stops inside `vfmlslq_laneq_low_f16`, before its `instructions` mnemonic and closing record.

Within the requested lines, the visible records are all Neon intrinsics. The chunk has 569 visible `name` fields plus the tail of the preceding `vcmla_rot180_laneq_f16` record. Every visible complete or partial record in this span declares `Architectures`, and the architecture distribution visible here is A64 for all 570 visible record/fragments and A32 for 283 of them.

## APIs Covered

The slice contains metadata records for these Neon API families:

- Complex floating multiply-accumulate: `vcmla_*` and `vcmlaq_*`, including rotations `rot90`, `rot180`, and `rot270`, scalar-lane and vector-lane forms, and `f16`, `f32`, and some q-form `f64` variants. Most map to `FCMLA`; one visible `vcmla_rot180_laneq_f32` entry has `instructions` beginning with `DUP` and an empty second string, which looks like a data anomaly or multi-step placeholder.
- Population count: `vcnt_*` and `vcntq_*` for `p8`, `s8`, and `u8`, mapping to `CNT`.
- Vector construction and lane movement: `vcombine_*`, `vcopy_lane_*`, `vcopy_laneq_*`, `vcopyq_lane_*`, `vcopyq_laneq_*`, and `vcreate_*`. These use register composition metadata and instructions such as `DUP`, `INS`, and `UNUSED`.
- Numeric conversion: a large `vcvt*` block covering vector, scalar, half, single, double, q-vector, high-half, fixed-point `*_n_*`, and explicit rounding families. Rounding variants include nearest/away (`vcvta*`), toward minus infinity (`vcvtm*`), nearest/ties (`vcvtn*`), and toward plus infinity (`vcvtp*`), plus signed and unsigned conversions. Instructions visible include `FCVTAS`, `FCVTAU`, `FCVTMS`, `FCVTMU`, `FCVTNS`, `FCVTNU`, `FCVTPS`, `FCVTPU`, `FCVTZS`, `FCVTZU`, `SCVTF`, `UCVTF`, `FCVTN`, `FCVTN2`, `FCVTL`, `FCVTL2`, `FCVTXN`, `FCVTXN2`.
- Floating division: `vdiv_*`, `vdivh_f16`, and `vdivq_*`, mapping to `FDIV`.
- Dot product: `vdot_*`, `vdot_lane_*`, `vdot_laneq_*`, and q forms for signed and unsigned 8-bit dot-product accumulation into 32-bit lanes, mapping to `SDOT` or `UDOT`.
- Duplication and scalar extraction: `vdup_lane_*`, `vdup_laneq_*`, `vdup_n_*`, `vdupq_lane_*`, `vdupq_laneq_*`, `vdupq_n_*`, plus scalar-size aliases `vdupb_*`, `vduph_*`, `vdups_*`, and `vdupd_*`. These primarily use `DUP` and register/lane preparation.
- Bitwise exclusive-or: `veor_*` and `veorq_*` for signed, unsigned, and polynomial vector types, mapping to `EOR`; `veor3q_*` maps to `EOR3` and is A64-only.
- Vector extract: `vext_*` and `vextq_*`, mapping to `EXT` with immediate lane/index arguments.
- Fused multiply-add: `vfma_*`, `vfmaq_*`, scalar-lane aliases `vfmah_*`, `vfmas_*`, `vfmad_*`, and `_n`, `_lane`, `_laneq` variants, mapping primarily to `FMLA` or scalar `FMADD`.
- Half-precision long fused multiply-add/subtract: `vfmlal_*`, `vfmlalq_*`, `vfmlsl_*`, and the beginning of `vfmlslq_*`. These widen `float16` operands into `float32` accumulators and use `FMLAL`, `FMLAL2`, `FMLSL`, or `FMLSL2` depending on low/high half and add/subtract form.

## Record Shape and Data Flow

Each intrinsic record is declarative metadata rather than executable control flow. The common fields are:

- `SIMD_ISA`: always `Neon` in this chunk.
- `name`: the exported intrinsic name.
- `arguments`: C-style intrinsic parameter strings such as vector operands, scalar immediates, lane immediates, and accumulator operands.
- `return_type.value`: the C-style result vector or scalar type.
- `Arguments_Preparation`: per-argument lowering hints, usually a target architectural register class and sometimes immediate bounds.
- `Architectures`: one or both of `A32` and `A64`.
- `instructions`: a list of instruction mnemonic alternatives or lowering steps.

The implicit generation flow for this data is: parse a record, derive the API signature from `name`, `arguments`, and `return_type`, validate immediate constraints from `Arguments_Preparation`, gate availability with `Architectures`, then map the intrinsic to the instruction mnemonic list. There are no local branches or functions in the JSON itself; control flow exists in downstream consumers that interpret these records.

## State and Constraints

The primary state encoded in the chunk is operand layout:

- Register bindings distinguish source and destination roles, for example `Vn`, `Vm`, and `Vd`, with element layouts such as `.8B`, `.4H`, `.2S`, `.4S`, `.2D`, and scalar lane forms like `.H`, `.S`, or `.D`.
- Accumulator-style APIs, especially `vcmla*`, `vfma*`, `vfmlal*`, and `vfmlsl*`, commonly bind argument `r` to `Vd`, showing destructive destination/update semantics in the architectural instruction model.
- Lane immediates carry explicit `minimum` and `maximum` bounds. Bounds vary by source vector width and element size: examples include one-lane-only scalar forms with maximum `0`, half-lane ranges such as `0..1`, four-lane ranges such as `0..3`, and eight-lane ranges such as `0..7`.
- Fixed-point conversion APIs use an immediate argument commonly named `n`, with bounds defined in `Arguments_Preparation`.
- Some `vcombine`/`vcreate` records use `UNUSED` register markers for operands or output components that are construction-only metadata rather than direct instruction operands.

## Dependencies

This chunk depends on the wider `arm_intrinsics.json` schema and the downstream stdarch generator that understands field names such as `Arguments_Preparation`, `Architectures`, and `instructions`. It also depends on Arm Neon type and instruction naming conventions:

- C intrinsic vector/scalar types including `float16x4_t`, `float16x8_t`, `float32x2_t`, `float32x4_t`, `float64x1_t`, `float64x2_t`, `int*`, `uint*`, and `poly*` vector forms.
- Arm instruction mnemonics including `FCMLA`, `CNT`, `DUP`, `INS`, `FCVT*`, `SCVTF`, `UCVTF`, `FDIV`, `SDOT`, `UDOT`, `EOR`, `EOR3`, `EXT`, `FMLA`, `FMADD`, `FMLAL`, `FMLAL2`, `FMLSL`, and `FMLSL2`.
- Architecture feature interpretation for A32 versus A64, including A64-only scalar and newer instructions such as some `f64`, `EOR3`, scalar conversion, and dot-product forms.

## Risks and Anomalies

- The chunk boundaries split records. Any automated per-chunk analysis must avoid treating this range as valid standalone JSON and must merge boundary context from adjacent chunks.
- `vcmla_rot180_laneq_f32` visibly lists `instructions` as `["DUP", ""]` rather than the expected `FCMLA` pattern used by nearby complex multiply records. This may be intentional multi-step lowering, an incomplete placeholder, or a data error requiring cross-check against the adjacent complete source record and generator behavior.
- Destructive accumulator register mappings can be easy to misread. For `vfmlal*` and `vfmlsl*`, argument `a` sometimes maps to `Vd.*` while `r` also maps to `Vd.*`, reflecting instruction encoding rather than independent source registers.
- Architecture lists are mixed across families. Many conversion and scalar q/d/h forms are A64-only while broad vector forms include A32 and A64; consumers must not infer availability from name prefix alone.
- Lane bounds are duplicated per intrinsic and are a likely source of off-by-one bugs, especially across `_lane` versus `_laneq`, scalar versus q-vector, and low/high half variants.
- `UNUSED` register markers in construction records need explicit handling by downstream code; treating them as real architectural registers would generate incorrect operands.

## Unresolved Cross-Chunk References

- The beginning of `vcmla_rot180_laneq_f16` is outside this chunk. The previous chunk must provide its `SIMD_ISA`, `name`, full first three arguments, and opening record context.
- The closing `instructions` list and terminator for `vfmlslq_laneq_low_f16` are outside this chunk. The next chunk must confirm its mnemonic, expected to be `FMLSL` from the visible low-half pattern.
- The following `vfmlslq_low_f16` record starts after this chunk and is needed to complete the q-form low/high/low-lane family summary.
- The apparent `DUP`/empty-instruction anomaly for `vcmla_rot180_laneq_f32` should be checked against adjacent `vcmla_rot180_*` records and any generator normalization rules elsewhere in the repository.
