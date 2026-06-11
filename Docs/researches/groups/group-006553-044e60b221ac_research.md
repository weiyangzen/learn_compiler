## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrMMA.td`

- Purpose: defines PowerPC MMA accumulator instructions, their masked/prefixed variants, future-ISA `wacc` forms, spill/restore pseudos, and SelectionDAG patterns that lower MMA intrinsics and accumulator build/extract nodes to concrete instructions.
- Important symbols:
  - Multiclasses like `ACC_UM_XOEO`, `ACC_UM_M844_XOEO`, `ACC_UM_M244_XO46`, `ACC_NEG_UM_M244_XOM84C`, `ACC_NEG_UM_M44_XOM84C`, `ACC_NEG_UM_M42_XOM84C` generate whole instruction families from one opcode/XO template.
  - Base instructions/pseudos: `XXMFACC`, `XXMTACC`, `XXSETACCZ`, `DMXXSETACCZ`, `XVI8GER4SPP`, `SPILL_*`, `RESTORE_*`, `BUILD_UACC`, `KILL_PAIR`.
  - Helper dags `ConcatsMMA` and `Extracts` describe how four VSX registers become a `v512i1` accumulator and how lanes are extracted back.
- Dependencies visible here:
  - Heavily depends on instruction formats and SDNodes defined elsewhere in the subset, especially `XForm_AT3`, `XX3Form_AT3_XAB6`, `MMIRR_*`, `PPCAccBuild`, `PPCxxmfacc`, `RCCp`, and register classes like `acc`, `wacc`, `uacc`, `vsrpevenrc`, `vsrc`.
  - Predicate gating is central: `MMA`, `PrefixInstrs`, `IsNotISAFuture`, `IsISAFuture`.
- Integration role:
  - Bridges frontend/backend MMA intrinsics such as `int_ppc_mma_xvf16ger2*`, `int_ppc_mma_pmxvf32ger*`, `int_ppc_mma_assemble_acc` to exact encodings.
  - Encodes the architectural split between legacy accumulator overlap behavior and future CPUs where `wacc`/DMR handling changes.
- Risks:
  - Large macro expansion surface means small XO/mask mistakes replicate across many instructions.
  - The future/non-future split is easy to desynchronize because nearly every family has paired `acc` and `wacc` definitions.
  - Register constraints are semantically important: early-clobber vs tied operands affect RA correctness and copy pressure.
  - Mask-width-specific prefixed forms (`u8imm`, `u4imm`, `u2imm`) must match the exact `MMIRR_*` format or encoding/asm text will drift.
- Study notes:
  - Read this file as three layers: instruction-family generators, standalone accumulator move/zero/spill ops, then intrinsic/pattern lowering.
  - The mnemonic suffixes encode behavior compactly: `PP` accumulating, `PN/NP/NN` operand negation modes, `PM*` prefixed masked forms, `W*` future `wacc` forms.
  - `v512i1` is the accumulator value type throughout pattern matching.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrP10.td`

- Purpose: foundational Power10/ISA 3.1 TableGen file. It defines new SDNodes, prefixed instruction formats, prefixed load/store families, paired-vector and MMA-support formats, Power10 scalar/vector instructions, PC-relative lowering, set-boolean lowering, and large `XXEVAL` pattern machinery.
- Important symbols/configuration:
  - SDTypes/SDNodes: `PPCxxsplti32dx`, `PPCAccBuild`, `PPCPairBuild`, `PPCAccExtractVsx`, `PPCPairExtractVsx`, `PPCxxmfacc`, `PPCsetbc`, `PPCsetbcr`, `PPClxvrzx`.
  - Core prefixed format base class `PI` carries 64-bit encoding layout and `TSFlags` like `Prefixed` and `MemriOp`.
  - Many reusable encoding classes live here: `MLS_DForm_*`, `8LS_DForm_*`, `8RR_*`, `XX3Form_AT3_XAB6`, `MMIRR_*`, `DQForm_XTp5_RA17_MEM`, `XForm_AT3`.
  - Predicate groups partition feature availability: `PrefixInstrs`, `HasP10Vector`, `PairedVectorMemops`, `PCRelativeMemops`, `IsISA3_1`, `HasVSX`, `HasFPU`.
  - Helper dags `RCCp`, `Concats`, `InsertEltShift` are shared building blocks for patterns.
- Dependencies visible here:
  - This file is the local dependency source for `PPCInstrMMA.td`: it defines the MMA-related instruction formats, accumulator SDNodes, register-copy helpers, and paired-vector composition rules that MMA patterns reuse.
  - It also depends on many pre-existing register classes, PatFrags, and base instruction classes not shown here (`I`, `XForm_*`, `VCMP`, `VAForm_1a`, etc.).
- Integration role:
  - Serves as the Power10 backend hub for encoding plus SelectionDAG lowering.
  - Prefixed loads/stores (`PL*`, `PST*`, `PLXV`, `PSTXV`, `PLXVP`, `PSTXVP`) tie generic loads/stores and PC-relative materialization nodes to ISA 3.1 instructions.
  - Set-boolean machinery (`SETBC*`, `P10ReverseSetBool`, `IntSetP10RevSetBool`, `FSetP10RevSetBool`) turns CR bits and comparisons into integer booleans efficiently.
  - `XXEVAL` support is unusually rich: reusable bitwise PatFrags plus many multiclasses encode immediate-selected ternary vector logic.
- Risks:
  - This is both an encoding library and a lowering file; mistakes in a format class can silently affect many instructions.
  - The prefixed addressing variants (`NAME`, `pc`, `nopc`, `onlypc`) are easy to misread; asm/parser-only forms and `PCRel` bit handling need tight consistency.
  - `XXEVAL` patterns are dense and immediate-driven; correctness depends on exact truth-table constants and register-class routing (`VSRC` vs `VRRC`).
  - Endianness-specific insert/extract patterns and 32/64-bit splits add another axis for subtle regressions.
- Study notes:
  - Start from the reusable encoding classes, then read the load/store families, then the pattern sections.
  - `RCCp` is the key adapter from generic vector register classes into `VSRC` for MMA/VSX instructions.
  - The file mixes assembler-facing instruction defs with codegen-only defs and asm-parser-only aliases; those flags matter when tracing behavior.

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrSPE.td`

- Purpose: defines the SPE extension instruction set, including scalar SPE floating-point ops, SPE vector ops, SPE-specific loads/stores, and selection pseudos/patterns.
- Important symbols:
  - Instruction forms: `EFXForm_*` for SPE FP-style ops, `EVXForm_*` for SPE vector ops, `EVXForm_D` for SPE displacement memory forms.
  - Predicate scope `HasSPE` and `DecoderNamespace = "SPE"` isolate this subtarget.
  - Representative instruction groups:
    - Double FP: `EFD*` family (`EFDADD`, `EFDMUL`, `EFDDIV`, conversions, compares).
    - Single FP: `EFS*` family (`EFSADD`, `EFSMUL`, `EFSDIV`, conversions, compares).
    - SPE vector/integer: `EVADDW`, `EVAND`, `EVOR`, `EVXOR`, `EVRLW`, `EVSLW`, many multiply-accumulate variants, `EVSEL`.
    - Memory ops: `EVLD*`, `EVST*`, plus asm-parser-only `SPELWZ`/`SPESTW*` shims for float register classes.
  - Selection pseudos after the main block: `SELECT_CC_SPE4`, `SELECT_CC_SPE`, `SELECT_SPE4`, `SELECT_SPE`.
- Dependencies visible here:
  - Uses generic PowerPC base classes and memory operands (`I`, `DForm_1`, `XForm_1`, `memrr`, `spe8dis`, `spe4dis`, etc.) plus SPE register classes `sperc` and `spe4rc`.
  - Relies on CR-bit combiners like `CRANDC`, `CRORC`, `CREQV`, `CRXOR` for select lowering.
- Integration role:
  - Provides direct instruction-selection patterns for many SPE scalar FP conversions/arithmetic ops.
  - Supplies custom/pseudo selection paths for SPE conditional select over `f32`/`f64`.
  - Encodes SPE-specific vector memory and arithmetic instructions needed by the subtarget backend.
- Risks:
  - Coverage is uneven: many ops have explicit DAG patterns, many others are encoding-only. It is easy to assume semantic lowering exists when it does not.
  - Several mnemonics/patterns look copy-paste sensitive; example: `EVFSCTUF`/`EVFSCTUIZ` assembly strings mirror neighboring names and deserve scrutiny when debugging assembler behavior.
  - Compare/select lowering depends on exact CR logical combinations; reversed operands change semantics.
- Study notes:
  - The file is organized by feature families: double FP, single FP, SPE vector ops, memory ops, then select/build/extract patterns.
  - `EFXForm_*` and `EVXForm_*` are nearly parallel; learning those layouts makes the rest of the file much easier to scan.
  - The bottom `PPCbuild_spe64`/`PPCextract_spe` patterns show how SPE 64-bit packed values are assembled and unpacked using `EVMERGE*`.
