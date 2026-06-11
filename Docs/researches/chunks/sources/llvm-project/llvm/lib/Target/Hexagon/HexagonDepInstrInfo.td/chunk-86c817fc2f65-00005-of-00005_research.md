## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepInstrInfo.td`

This chunk defines a large tail section of Hexagon TableGen instruction records, mostly HVX vector (`V6_*`) operations, privileged/system/cache/TLB/control (`Y2_*`, `Y4_*`, `Y5_*`, `Y6_*`) operations, plus deprecated (`dep_*`) and duplicate/non-parsable pseudo (`dup_*`) instruction forms. These `HInst` records provide assembler strings, operand classes, instruction types, encodings, feature predicates, scheduling/slot flags, side-effect metadata, and decoder namespace selection.

Important symbols and patterns:
- HVX shuffle/pack/unpack/extend/subtract family: `V6_vsh*`, `V6_vsub*`, `V6_vunpack*`, `V6_vz*`, `V6_vxor`.
- HVX floating/qfloat subtracts: `V6_vsub_hf`, `V6_vsub_qf16`, `V6_vsub_qf32`, `V6_vsub_sf`, gated by combinations such as `UseHVXV68`, `UseHVXV79`, `UseHVXV81`, `UseHVXQFloat`, and `UseHVXIEEEFP`.
- HVX Z-register memory/extract operations: `V6_zLd_*`, `V6_zextract`, `V6_zld0`, `V6_zldp0`, gated by `UseHVXV66` and sometimes `UseZReg`.
- System/cache/TLB/control operations: `Y2_barrier`, `Y2_break`, cache maintenance instructions like `Y2_dccleana`, `Y2_dcinva`, instruction-cache operations like `Y2_icinva`, TLB operations like `Y2_tlbp`, `Y2_tlbw`, and L2 operations across `Y4_*`/`Y5_*`/`Y6_*`.
- Deprecated encodable forms: `dep_A2_addsat`, `dep_A2_subsat`, `dep_S2_packhl`.
- Duplicate V73 pseudo forms: `dup_A2_add`, `dup_A2_addi`, `dup_L2_loadri_io`, `dup_S2_storeri_io`, etc., marked `AsmVariantName = "NonParsable"` and `isPseudo = 1`.

Configuration is encoded through TableGen fields:
- `Inst{...}` bit assignments define binary opcode layouts.
- `Enc_*`, `tc_*`, and `Type*` parameters tie records to encoding classes, template classes, and scheduling/type categories.
- Feature predicates such as `Requires<[UseHVXV60]>`, `Requires<[HasV73]>`, and `Requires<[HasV68]>` control availability by architecture/HVX generation.
- `DecoderNamespace = "EXT_mmvec"` is consistently used for HVX/vector extension decoding.
- `isPseudo`, `isCodeGenOnly`, and `PSEUDO` distinguish mapping or alias forms from real encodable instructions.
- `hasNewValue`, `opNewValue`, `hasNewValue2`, and `opNewValue2` model Hexagon new-value forwarding.
- `Constraints` tie output operands to input operands for read-modify-write, post-increment, accumulator, and in-place vector forms.
- Memory and side-effect metadata includes `mayLoad`, `mayStore`, `hasSideEffects`, `addrMode`, `accessSize`, `isSolo`, `isSoloAX`, and slot restriction flags.

Dependencies visible in the chunk are all TableGen-level entities: register classes such as `HvxVR`, `HvxWR`, `HvxQR`, `IntRegs`, `PredRegs`, `DoubleRegs`, `SysRegs`, `SysRegs64`; immediate classes such as `s4_0Imm`, `s3_0Imm`, `u1_0Imm`, `s32_0Imm`; architectural predicates like `UseHVXV60`, `UseHVXV62`, `UseHVXV66`, `UseHVXV68`, `HasV73`, `HasV81`; and special registers/resources such as `USR_OVF`, `SGP0`, `SGP1`, `FRAMEKEY`, `FRAMELIMIT`, `R29`, `R30`, and `R31`.

Integration role: this file is a source of truth for Hexagon instruction descriptions consumed by LLVM TableGen to generate assembler/disassembler, encoding/decoding, instruction metadata, feature gating, and codegen-visible pseudo-instruction information. The alternate `_alt`, `_map`, `dep_*`, and `dup_*` records appear to support mnemonic aliases, deprecated assembly spellings, codegen mapping, or duplicate forms that should exist internally without being parsed normally.

Risks and sharp edges:
- Encoding correctness is fragile: many instructions share the same `Enc_*` class and differ only by small `Inst{}` fields.
- Pseudo/real pairing must stay consistent in operands, constraints, feature predicates, and new-value metadata.
- Feature predicates are critical; several similarly named floating/qfloat operations require different HVX versions and floating-point capabilities.
- Side-effect and memory flags affect scheduling and optimization legality, especially cache, TLB, barrier, DMA, and Z-register memory instructions.
- In-place constraints like `$Vx32 = $Vx32in` and post-increment constraints like `$Rx32 = $Rx32in` are semantically important and easy to omit.
- Some records expose special architectural resources through `Uses`/`Defs`; mistakes there can affect register allocation and instruction scheduling.

Study notes:
- Treat each `HInst` as both syntax and machine semantics metadata, not just an assembler mnemonic.
- For HVX records, compare `_alt` pseudo forms against their encodable base instruction to understand aliasing and codegen-only mappings.
- For `Y*` system instructions, focus on `isSolo`, `isSoloAX`, `hasSideEffects`, `mayStore`, and special register uses before reasoning about optimization behavior.
- For `dup_*` forms, note the deliberate `AsmVariantName = "NonParsable"` marker: these are likely internal duplicate patterns rather than normal assembly entry points.
