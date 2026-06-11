## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoP.td`
This TableGen file is the main definition surface for LLVM’s experimental RISC-V `P` packed-SIMD extension. It covers assembler operands, binary encodings, instruction families, pseudo/alias assembly forms, and SelectionDAG patterns that map scalar and packed-vector IR onto `P` instructions.

Important symbols/configuration:
- Immediate operand definitions: `simm8_pli_b`, `simm10_plui`, `simm10_pli_h`, `simm10_pli_w`, and `RISCVUImmPlus1Op` (`uimm4_plus1`/`uimm5_plus1`/`uimm6_plus1`) encode unusual immediate semantics, including “encoded as imm-1” and sign-extended splat-style loads.
- Encoding templates: `RVPLoadImm_i`, `PLI_i`, `PLUI_i`, `RVPWideningBase`, `RVPNarrowingBase`, `RVPPairBase`, and the various shift/binary/unary/ternary subclasses are the structural backbone. Most later instruction defs are thin instantiations of these templates.
- Feature gating is pervasive: `HasStdExtP` is the base predicate; many defs split on `IsRV32` vs `IsRV64`, sometimes with `DecoderNamespace = "RV32Only"`.
- Saturating operations explicitly mark `Defs = [VXSAT]`; load-immediate forms like `PLI_*`/`PLUI_*` are marked `isReMaterializable` and `isAsCheapAsAMove`.
- Codegen-facing custom DAG nodes and helpers (`riscv_addd`, `riscv_nsrl`, `RISCVBuildPairGPRVec`, `IncImm`, `BuildGPRPair`) connect IR/legalized DAG shapes to packed instructions.

Dependencies/integration role:
- Relies heavily on base RISCV TableGen infrastructure not shown here: `RVInst*`, `RVInstRBase`, `RVInstIBase`, operand classes like `GPRPairRV32`, opcodes like `OPC_OP_IMM_32`, and pattern helpers like `PatGprGpr`.
- Integrates three layers at once: MC/asm encoding-decoding, instruction selection patterns, and alias/canonical spelling behavior.
- RV32 “pair” support is especially important: many 64-bit packed behaviors are represented using `GPRPairRV32`, with comments pointing to custom lowering/isel handling.

Risks:
- The file is explicitly tied to an unratified experimental extension, so encoding and mnemonic churn is a real maintenance risk.
- The template fan-out is large; RV32/RV64, widening/narrowing, pair/non-pair, and immediate/register variants are easy to let drift semantically.
- Several immediates have non-obvious encoding rules (`Plus1`, split bit placement, signed-but-splatted semantics), so assembler/parser and codegen bugs can hide in operand plumbing.
- Many instructions depend on tied operands, early semantic comments, or canonical alias printing; regressions can appear in asm/disasm even when encodings remain correct.

Study notes:
- Read this file top-down by abstraction level: operands, encoding templates, concrete instruction defs, aliases, then DAG patterns.
- For understanding a mnemonic family, trace the instantiation back to its template rather than reading each `def` in isolation.
- The most valuable split is RV64 scalar-packed operations versus RV32 pair-based emulation, because they use different register classes and pattern paths.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoQ.td`
This file defines the RISC-V `Q` quad-precision floating-point extension in TableGen. Compared with `P` and `V`, it is compact: mostly direct instantiation of generic floating-point instruction templates for `f128`/`FPR128`.

Important symbols/configuration:
- `QExt : ExtInfo<..., [HasStdExtQ], f128, FPR128, FPR32, FPR64, ?>` is the central type descriptor. `QExts` and `QExtsRV64` drive the later `foreach` expansion.
- Base load/store defs: `FLQ` and `FSQ` use `FPLoad_r`/`FPStore_r` with 128-bit scheduling classes `WriteFLD128` / `WriteFST128`.
- Arithmetic, FMA, conversion, compare, classify, and integer-conversion instructions are all emitted through generic multiclasses such as `FPFMA_rrr_frm_m`, `FPALU_rr_frm_m`, `FPUnaryOp_r_frm_m`, and `FPCmp_rr_m`.
- RV64-only integer conversions (`FCVT_L_Q`, `FCVT_LU_Q`, `FCVT_Q_L`, `FCVT_Q_LU`) are isolated in `QExtsRV64`.

Dependencies/integration role:
- Depends on generic FP TableGen templates and scheduler resources defined elsewhere. This file’s job is mostly to bind those abstractions to the `Q` extension’s type/register class and opcodes.
- Integrates asm aliases too: short forms like `fmv.q`, `fabs.q`, `fneg.q`, `fgt.q`, `fge.q`, and zero-offset `flq/fsq`.
- Pseudos `PseudoFLQ` and `PseudoFSQ` indicate interaction with later expansion/lowering stages for symbolic or nontrivial addressing cases.

Risks:
- Correctness is concentrated in generic template parameters and scheduler selection; small parameter mistakes would affect many instructions uniformly.
- `frm` vs `frmlegacy` split matters for conversions and could be easy to misuse when adding new defs.
- Alias behavior intentionally prefers canonical compare mnemonics (`flt.q`/`fle.q`), so tests must distinguish accepted aliases from printed forms.

Study notes:
- Treat `QExt` as the anchor. Most of the file is “generic FP instruction family + `QExt`”.
- The scheduling annotations are high-value: they show intended execution class differences across add/mul/div/sqrt/convert/compare even though the instruction bodies are generic.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoSFB.td`
This file defines pseudo-instructions for Short Forward Branch (SFB) based conditional execution/select patterns. It is not defining real ISA encodings; it is defining SelectionDAG-visible pseudos that later expand into branches plus dataflow-preserving instruction sequences.

Important symbols/configuration:
- Custom operand types: `bcc_opcode` carries a branch opcode as an operand; `sfb_rhs` is a `GPR` operand with a distinct `OPERAND_SFB_RHS` tag.
- `SDNodeXForm`s `CCtoRISCVBCC`, `CCtoQC_E_BccI`, `CCtoQC_BccI`, and `RISCVCCtoRISCVBCC` convert generic condition codes into encoded branch-selection operands, generally after inverting the condition.
- Core select pseudo: `PseudoCCMOVGPR` models “return falsev unless condition is true, then move truev”. A separate `PseudoCCMOVGPRNoX0` exists for conditional-move-fusion cases that rely on `c.mv` encoding restrictions.
- Reusable pseudo classes: `SFBALU_rr`, `SFBALU_ri`, `SFBLUI`, `SFBLoad`, `SFBShift_ri`, `SFBShiftW_ri` are templates for conditional ALU/load/shift forms used by `optimizeSelect`.
- Capability is segmented by predicates: `HasShortForwardBranchIALU`, `HasShortForwardBranchIMinMax`, `HasShortForwardBranchIMul`, `HasShortForwardBranchILoad`, and `HasConditionalMoveFusion`.

Dependencies/integration role:
- Depends on `RISCVCC` helpers, SelectionDAG condition codes, and later pseudo expansion in `RISCVExpandPseudoInsts` and size accounting in `getInstSizeInBytes` as noted in comments.
- Bridges mid-level select patterns (`riscv_selectcc`, `abs`) to branch-based instruction sequences without exposing those mechanics in earlier compiler stages.
- Scheduling resources (`WriteSFB`, `ReadSFBALU`, `ReadSFBJmp`) let the scheduler reason about pseudos before expansion.

Risks:
- The condition inversion logic is subtle and central; getting the wrong inverse or wrong select opcode class would silently miscompile.
- Size comments show that code size accounting is external; pseudo definition changes require corresponding updates elsewhere.
- Constraint usage (`$dst = $falsev`) is semantically important because the “false” value is the default path and expansion relies on that tied register behavior.
- Load/minmax/mul coverage is feature-fragmented; support gaps are intentional but easy to overlook in pattern debugging.

Study notes:
- Read this file as a lowering strategy for `select` and branchless idioms, not as ISA content.
- The most useful path is: pattern -> pseudo operand encoding (`bcc_opcode`) -> later expansion contract described in comments.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoV.td`
This is the main TableGen definition file for the RISC-V `V` vector extension. It is broad in scope: operand parsing/printing, vector-specific scheduling abstractions, instruction templates, large multiclass families, concrete instruction defs, aliases, metadata tables for memory ops, and includes for pseudo/pattern extensions.

Important symbols/configuration:
- Operand classes: `VTypeIAsmOperand`/`VTypeIOp10`/`VTypeIOp11` parse and print `vtypei`; `VMaskOp` and `VMaskCarryInOp` encode optional mask `v0.t` versus mandatory carry-in `v0`.
- Vector immediates include `simm5`, `simm5_plus1`, and `simm5_plus1_nonzero`, which support compare pseudo expansion and signed immediate forms.
- Scheduling infrastructure is unusually rich. `SchedCommon` computes read/write resource lists based on instruction naming conventions (`_MASK`, `_TIED`), masking, passthru behavior, LMUL/SEW, and special cases. The many `Sched*` subclasses and memory schedulers (`VLESched`, `VLSSched`, `VLXSEGSched`, etc.) make scheduling a first-class concern.
- Instruction template layer is extensive: load/store classes (`VUnitStrideLoad`, `VIndexedStore`, segment variants), ALU forms (`VALUVV`, `VALUVX`, `VALUVI`, masked/no-mask variants), MAC forms, unary-vs2 forms, and many multiclasses (`VALU_IV_V_X_I`, `VMAC_FV_V_F`, `VCMP_IV_V_X_I`, `VGTR_IV_V_X_I`, etc.).
- Concrete defs span `vset*`, all major vector memory modes, integer and floating-point arithmetic, widening/narrowing operations, reductions, mask operations, scalar/vector moves, slide/gather/compress, and segment memory families.
- The file ends by including `RISCVInstrInfoVPseudos.td`, `RISCVInstrInfoZvfbf.td`, `RISCVInstrInfoVVLPatterns.td`, and `RISCVInstrInfoVSDPatterns.td`, so this is a central hub rather than a complete standalone description.

Dependencies/integration role:
- Depends on many base classes and enums not shown here: `RVInstV*`, `RISCVWidth`, `RISCVMOP`, vector register classes (`VR`, `VRM2`, `VRM4`, `VRM8`, `VMV0`), scheduler resources, and global special registers like `VL`, `VTYPE`, `FRM`.
- Integrates MC parsing/printing, scheduler modeling, alias behavior, semantic constraints (`VS1VS2Constraint`, `DestEEW`, `ReadsPastVL`, `ElementsDependOn`), and downstream codegen through included pseudo/pattern files.
- `RISCVBaseVXMemOpTable` builds a metadata table keyed by base instruction for indexed vector memory ops; this is tooling/runtime integration beyond plain instruction defs.

Risks:
- The masking model is subtle. `vm`, optional `v0.t`, carry-in `v0`, passthru reads, and tied masked operands all affect encoding, scheduling, and legality.
- Early-clobber and overlap constraints (`WidenV`, `WidenW`, `SlideUp`, `Vrgather`, `Vcompress`, `WidenCvt`) are correctness-critical for legal register allocation.
- Scheduler derivation depends partly on naming conventions in `SchedCommon`; renaming or adding instruction variants without matching conventions could produce incorrect resource modeling.
- Many aliases invert operands or encode semantic shortcuts (`vneg`, `vnot`, `vfabs`, `vwcvt`, compare aliases). Canonical printing and accepted spelling can diverge.
- Segment/indexed load-store generation uses nested `foreach` blocks; coverage is systematic but easy to misread, especially around RV64-only indexed `e64` forms.

Study notes:
- The file is easiest to understand in layers: operand defs -> scheduling DSL -> instruction templates -> multiclasses -> concrete instruction families.
- For any mnemonic family, find the multiclass first; most instruction behavior comes from the template stack, not the final `defm`.
- `ElementsDependOn`, `DestEEW`, `VS1VS2Constraint`, and `ReadsPastVL` are high-signal fields for semantic legality and optimization behavior.
