# Chunk Research: chunk_11926dec4db9_0016

Source: `sources/rust/library/stdarch/intrinsics_data/arm_intrinsics.json`  
Line range: 243677-260395

## Scope

This chunk is a data-only segment of the Arm stdarch intrinsic metadata table. It contains JSON objects for Neon intrinsics and does not define Rust code directly. The records describe intrinsic names, C-style argument signatures, return types, operand/register preparation, supported architectures, and target instruction mnemonics consumed by downstream stdarch generation tooling.

The requested range starts inside the closing `instructions` block for `vluti4q_lane_s16_x2`, then continues through complete records from `vluti4q_lane_s8` onward. It ends at the beginning of the `vpaddq_u32` record, so that final intrinsic is incomplete in this chunk.

Within the overlapped records, the visible API families are:

- LUTI4 table-lookup intrinsics: `vluti4q_lane_*` and `vluti4q_laneq_*`.
- Min/max and minNum/maxNum intrinsics: `vmax*`, `vmaxnm*`, `vmin*`, and `vminnm*`, including vector, scalar, pairwise, and across-vector reductions.
- Multiply-accumulate/subtract families: `vmla*`, `vmlal*`, `vmls*`, `vmlsl*`, including high-half, lane, laneq, scalar-by-vector, and widening variants.
- Matrix multiply accumulate: `vmmlaq_s32` and `vmmlaq_u32`.
- Move, duplicate, widen, and narrow families: `vmov*_n_*`, `vmovl*`, and `vmovn*`.
- Multiply families: `vmul*`, `vmull*`, polynomial `vmul*_p*`, and extended multiply `vmulx*`.
- Bitwise and negation families: `vmvn*`, `vneg*`, `vorn*`, and `vorr*`.
- Pairwise add/accumulate families: `vpadal*`, `vpadd*`, and `vpaddl*`; `vpaddq_u32` begins at the end of the requested range.

## APIs And Data Shape

Each complete intrinsic object in this chunk follows the same generator-facing schema:

- `SIMD_ISA`: always `Neon` for the visible records.
- `name`: the exported intrinsic identifier, such as `vmaxq_f32`, `vmlal_lane_s16`, or `vmulxq_laneq_f64`.
- `arguments`: ordered C/ACLE-style argument declarations, including vector types, scalar types, and immediate lane/index arguments.
- `return_type.value`: the intrinsic result type.
- `Arguments_Preparation`: maps each argument or sub-field to either an architectural register view or an immediate bound.
- `Architectures`: one of `["v7", "A32", "A64"]`, `["A32", "A64"]`, or `["A64"]` for this range.
- `instructions`: a one-element instruction sequence for all parsed records in this span; mnemonics include `LUTI4`, `FMAX`, `SMAX`, `UMAX`, `FMIN`, `MLA`, `MLS`, `SMLAL`, `UMLAL`, `SMLSL`, `UMLSL`, `DUP`, `SSHLL`, `USHLL`, `XTN`, `FMUL`, `MUL`, `PMUL`, `SMULL`, `UMULL`, `PMULL`, `FMULX`, `MVN`, `FNEG`, `NEG`, `ORN`, `ORR`, `SADALP`, `UADALP`, `FADDP`, `ADDP`, `SADDLP`, and `UADDLP`.

The chunk overlaps 567 intrinsic records when parsed by JSON object source span. Because the first and last records are partial at the requested line boundaries, only adjacent chunks can supply their full object text.

## Control Flow

There is no executable control flow in this JSON chunk. The implied flow is in external tooling:

1. The generator reads each object in table order.
2. It maps `name`, `arguments`, and `return_type` into public intrinsic declarations and tests/docs metadata.
3. It uses `Arguments_Preparation` to select register classes, lane/index immediate constraints, vector element arrangements, and tuple element registers such as `vn.val[0]` and `vn.val[1]`.
4. It uses `Architectures` to gate generation for Armv7/AArch32/AArch64 availability.
5. It uses `instructions` to associate each intrinsic with one Arm instruction mnemonic or a generator pseudo-marker.

The table order is semantically useful for humans and generators because related overload groups are contiguous: min/max groups precede multiply-accumulate groups, move/widen/narrow groups precede multiply groups, and pairwise add groups begin near the end.

## State And Constraints

The state represented here is static intrinsic metadata rather than mutable runtime state.

Important visible constraints include:

- Architecture availability is per intrinsic. Many integer/vector operations are available for `v7`, `A32`, and `A64`; several scalar, double-precision, half-precision, pairwise, and newer operations are `A64` only; some half-precision vector floating operations are `A32` and `A64`.
- Lane and index arguments are explicit immediates with `minimum` and `maximum` bounds. Examples include LUTI4 `index` ranges of `0..0`, `0..1`, or `0..3`; lane forms with `lane` ranges of `0..1`, `0..3`, or `0..7`; and scalar double forms with a single valid lane `0..0`.
- Register preparation encodes vector widths and element shapes, such as `Vn.8B`, `Vn.4H`, `Vn.2S`, `Vn.2D`, `Vn.16B`, `Vn.8H`, `Vn.4S`, and scalar registers like `Hn`, `Sn`, and `Dn`.
- Widening/narrowing records change return width relative to inputs. Examples include `vmovl*` via `SSHLL`/`USHLL`, `vmovn*` via `XTN`, `vmlal*`/`vmlsl*` via long accumulate instructions, and `vmull*` via long multiply instructions.
- High-half variants use `*2` instruction mnemonics such as `SMLAL2`, `UMLAL2`, `SMLSL2`, `UMLSL2`, `SMULL2`, `UMULL2`, `PMULL2`, `SSHLL2`, `USHLL2`, and `XTN2`.
- The visible `vmla_*`, `vmlaq_*`, `vmls_*`, `vmlsq_*`, and related floating scalar-by-vector records include several `instructions` entries containing the literal `result`, which appears to be a generator pseudo-instruction or special lowering marker rather than an Arm mnemonic.

## Dependencies

This chunk depends on the surrounding `arm_intrinsics.json` file remaining a valid top-level JSON array. Because this range begins and ends inside objects, it cannot be parsed independently as complete JSON.

External dependencies are implicit:

- stdarch generation code must understand the `SIMD_ISA`, `Arguments_Preparation`, `Architectures`, and `instructions` schema.
- Type names such as `int8x8_t`, `float32x4_t`, `poly64x2_t`, and tuple forms such as `uint16x8x2_t` must match the Arm/ACLE type model used elsewhere in stdarch.
- Register notation such as `Vn.4S`, `Vm.8H`, `Da`, `Sn`, and `Vm.D[index]` must match the generator's operand/register parser.
- Immediate bounds in `Arguments_Preparation` must be enforced by generated intrinsic signatures, compile-time checks, or compiler builtins.
- Instruction names and architecture gates must match LLVM/backend support and Arm architectural availability.

## Risks

- The requested range starts mid-record at line 243677. A per-file merged report must include the previous chunk to reconstruct `vluti4q_lane_s16_x2` fully.
- The requested range ends mid-record at line 260395. A per-file merged report must include the next chunk to reconstruct `vpaddq_u32` and the following pairwise-add records.
- The schema is repetitive and mechanically generated. A single incorrect register arrangement, architecture list, return type, or immediate bound in one overload can compile into a wrong public intrinsic while looking consistent with nearby records.
- Lane/index bounds are safety-critical metadata. Incorrect maxima for `lane`, `laneq`, or LUTI4 `index` arguments would allow invalid immediate encodings or reject valid source programs.
- The `instructions: [["result"]]` records are unresolved in this chunk. If that marker is not handled consistently by the generator, it could be mistaken for a real instruction mnemonic or lose the intended lowering rule.
- Some instruction groups map several type families to the same bitwise instruction, such as `ORR`, `ORN`, and `MVN` using `.16B` register views for many element types. Consumers must preserve type-level API distinctions even when instruction selection is bitwise.
- Architecture gates vary within families. For example, some reduction and scalar forms are `A64` only while nearby vector forms support `v7`/`A32`; merging or deduplicating records by name prefix could accidentally broaden availability.

## Unresolved Cross-Chunk References

- Previous chunk: required to complete `vluti4q_lane_s16_x2`, including its name, arguments, return type, register preparation, architecture list, and the start of its `instructions` block.
- Previous chunk: required to understand the earlier LUTI4 family records that lead into the visible `vluti4q_lane_*` and `vluti4q_laneq_*` tail.
- Next chunk: required to complete `vpaddq_u32`, including its return type, register preparation, architecture list, and `ADDP` instruction mapping.
- Next chunk: likely continues the remaining `vpaddq_*` overloads and subsequent Neon intrinsic families, needed to confirm whether the pairwise-add family is complete and consistently gated.
- Generator code outside this JSON file: required to resolve the meaning of the pseudo `result` instruction marker and to confirm how lane/index immediates are enforced in generated Rust APIs.
