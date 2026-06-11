## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepInstrInfo.td`

This chunk is a large TableGen instruction-definition slice for Qualcomm Hexagon HVX/Vector extension instructions. It defines many `HInst` records for the `EXT_mmvec` decoder namespace, covering vector memory stores, arithmetic, shifts, compares, conversions, gathers/scatters, multiply/accumulate forms, and pseudo mnemonic aliases.

Important symbols and patterns:
- `def V6_* : HInst<...>` records define assembler syntax, operands, scheduling/class tags, instruction type, encoding class, feature requirements, and per-instruction metadata.
- Feature gates are expressed with `Requires<[...]>`, commonly `UseHVXV60`, `UseHVXV62`, `UseHVXV65`, `UseHVXV66`, `UseHVXV68`, `UseHVXV69`, `UseHVXV73`, `UseHVXV79`, `UseHVXV81`, plus capability flags like `UseHVXIEEEFP`, `UseHVXQFloat`, `UseHVXFloatingPoint`, and `UseZReg`.
- Operand classes include scalar registers (`IntRegs`, `IntRegsLow8`, `DoubleRegs`, `PredRegs`, `ModRegs`) and HVX register classes (`HvxVR`, `HvxWR`, `HvxQR`, `HvxVQR`).
- Encoding is specified through `Enc_*` classes plus bit assignments such as `Inst{7-5}`, `Inst{13-13}`, `Inst{31-21}`, and wider fixed fields.
- Instruction behavior flags include `isCVI`, `isHVXALU`, `isHVXALU2SRC`, `isAccumulator`, `isPredicated`, `isPredicatedFalse`, `mayLoad`, `mayStore`, `isCVLoad`, `hasNewValue`, `opNewValue`, `hasNewValue2`, `opNewValue2`, `hasUnaryRestriction`, `hasHvxTmp`, `isRegSequence`, `isNonTemporal`, `isPseudo`, and `isCodeGenOnly`.
- Tied operands are represented with `Constraints`, e.g. `"$Rx32 = $Rx32in"`, `"$Vx32 = $Vx32in"`, `"$Qx4 = $Qx4in"`.

Major visible instruction families:
- Vector stores: `V6_vS32b_*` variants for normal, predicated, qpredicated, post-increment, modifier-update, and non-temporal HVX vector memory stores.
- Scatter/gather: `V6_vgatherm*`, `V6_vscatterm*`, including word/halfword access, predicate forms, accumulation forms, and `VTMP` definitions.
- Arithmetic and logical ops: `vadd`, `vabs`, `vavg`, `vnavg`, `vand`, `vor`, `vnot`, `vmax`, `vmin`, saturating variants, double-vector variants, accumulator variants, and pseudo `_alt` aliases.
- Shift/align/pack ops: `vasl`, `vasr`, `vlsr`, `vror`, `vrotr`, `valign`, `vlalign`, `vpack`, `vround`, `vsat`.
- Compare predicates: `veq*`, `vgt*` with base, `and`, `or`, and `xor` accumulation/update forms over byte/half/word and floating/qfloat variants.
- Floating/qfloat conversions and math: `vabs_*`, `vadd_*`, `vmpy_*`, `vfmin`, `vfmax`, `vfneg`, `vconv_*`, `vcvt_*`, `vilog2_*`.
- Multiply families: `vdmpy*`, `vmpy*`, `vmpa*`, `vrmpy*`, including scalar-register, vector-vector, double-vector, accumulator, saturating, rounding, and Z-register `vrmpyz*` forms.

Dependencies and integration role:
- These records depend on Hexagon TableGen classes/enums defined elsewhere, such as `HInst`, `Enc_*`, `TypeCVI_*`, `tc_*`, operand/register classes, feature predicates, access-size enums, and namespace conventions.
- TableGen consumes this data to generate assembler/disassembler tables, instruction encodings, scheduling/type metadata, register constraints, feature availability checks, and codegen-only pseudo mappings.
- `_alt` definitions are mostly pseudo/codegen-only mnemonic mappings, preserving user-facing or intrinsic-like aliases while lowering to real encodable instructions.

Risks and correctness concerns:
- Encoding-bit collisions are the highest-risk area: many definitions share the same `Enc_*` class and differ only by small `Inst{}` fields.
- Feature gating must match hardware availability; several qfloat/IEEE/f8/bfloat forms use newer HVX requirements and would misassemble or miscompile if gated incorrectly.
- Tied operand constraints are essential for post-increment, predicate accumulation, and accumulator forms. Missing or wrong constraints could corrupt register allocation.
- `hasNewValue` / `opNewValue` metadata affects packetization and forwarding behavior; incorrect values can produce invalid Hexagon packets.
- Pseudo `_alt` entries are marked `isCodeGenOnly`; if real/pseudo status drifts, assembler visibility or lowering behavior may change unexpectedly.
- The chunk starts and ends mid-file, with the first and last definitions truncated, so surrounding context may define additional shared classes or complete partial records.

Study notes:
- Read each instruction family as a matrix: element width/type, signedness, scalar vs vector input, accumulator vs non-accumulator, predicated vs unpredicated, and real encoding vs pseudo alias.
- For memory forms, track `addrMode`, `accessSize`, `mayLoad`/`mayStore`, `Defs`, and tied base-register constraints together.
- For arithmetic forms, compare `Inst{7-5}` and `Inst{31-21}` across variants; those fields often encode the operation subtype.
- For pseudo aliases, verify the printed syntax and `Requires` line against the corresponding real instruction family before assuming equivalence.
