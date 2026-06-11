## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVOptWInstrs.cpp`
- Purpose/integration: RV64 `MachineFunctionPass` that removes redundant `sext.w` patterns and canonicalizes `*W` vs non-`W` machine opcodes after instruction selection, preserving CFG.
- Key symbols/config: `RISCVOptWInstrs`, stats (`NumRemovedSExtW`, `NumTransformedToWInstrs`, `NumTransformedToNonWInstrs`), hidden flags `riscv-disable-sextw-removal` and `riscv-disable-strip-w-suffix`, plus `runOnMachineFunction()` gating on `ST.is64Bit()`.
- Core logic/deps: `hasAllNBitUsers()` walks MI SSA uses through a large opcode whitelist to prove only low bits are demanded; `isSignExtendingOpW()` and `isSignExtendedW()` prove values are already sign-extended, sometimes by rewriting “fixable” defs via `getWOp()`. Depends on `RISCVInstrInfo`, `RISCVSubtarget`, `MachineRegisterInfo`, vector helpers (`getRVVMCOpcode`, SEW/VL metadata), and `RISCVMachineFunctionInfo`/IR function return attributes for ABI-aware sign-extension reasoning.
- Risks/study notes: correctness is conservative and heavily table-driven; unknown opcodes, non-virtual regs, or multi-def instructions stop optimization. Replacing opcodes clears `NoSWrap`/`NoUWrap`/`IsExact`, so semantic flags are intentionally dropped. The TODO about “multiple interdependent transformations” marks an explicit analysis limitation.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVPassRegistry.def`
- Purpose/integration: tiny X-macro registry fragment for RISC-V backend passes.
- Key symbols/config: defines one `FUNCTION_PASS` entry, `"riscv-codegenprepare"` mapped to `RISCVCodeGenPreparePass(this)`, with fallback macro definitions when included in different contexts.
- Risks/study notes: this file is declarative glue only; ordering and expansion semantics are controlled by includers, so mistakes here affect pass registration rather than pass behavior.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVPfmCounters.td`
- Purpose/integration: TableGen description of RISC-V hardware performance counters for perf-style tooling metadata.
- Key symbols/config: `CpuCyclesPfmCounter : PfmCounter<"CYCLES">`, `DefaultPfmCounters` setting `CycleCounter`, and `PfmCountersDefaultBinding<DefaultPfmCounters>`.
- Risks/study notes: currently exposes only cycles; any richer PMU modeling must be added elsewhere. This is backend metadata, not executable pass logic.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVPostRAExpandPseudoInsts.cpp`
- Purpose/integration: post-register-allocation `MachineFunctionPass` that lowers selected RISC-V pseudos before post-RA scheduling.
- Key symbols/config: `RISCVPostRAExpandPseudo`, handlers for `PseudoMovImm`, `PseudoMovAddr`, and `PseudoMERGE`; `transferImpOps()` preserves variable implicit operands during expansion.
- Core logic/deps: `expandMovImm()` delegates to `RISCVInstrInfo::movImm`; `expandMovAddr()` emits `LUI` + `ADDI`; `expandMERGE()` chooses `MVMN`, `MVM`, `MERGE`, or `ADDI`+`MERGE` depending on destination aliasing. Uses `MachineInstrBuilder`, `RISCVInstrInfo`, and MI kill/dead/renamable flags.
- Risks/study notes: pseudo lowering relies on exact operand conventions and alias checks (`dst == op1/op2/op3`). The extra-move path carefully preserves kill semantics; that is a likely regression point if operand layouts change.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVProcessors.td`
- Purpose/integration: main TableGen catalog of supported RISC-V CPU models and tuning bundles used by `-mcpu=`/subtarget selection.
- Key symbols/config: `RISCVTuneInfo`, `RISCVTuneInfoTable`, `getRISCVTuneInfo`, `RISCVProcessorModel`, `RISCVTuneProcessorModel`, and many concrete processor defs such as `GENERIC_RV64`, `SIFIVE_P550`, `VENTANA_VEYRON_V1`, `SPACEMIT_X100`, `XUANTIE_C920V2`.
- Core logic/deps: ties processor names to scheduling models, ISA feature lists, tune-feature lists, optional `DefaultMarch`, configurable tune features, and occasionally hardware IDs (`MVendorID`, `MArchID`, `MImpID`). Reuses profile feature sets like `RVA23U64Features` and many `FeatureStdExt*`/`Tune*` records.
- Risks/study notes: this is high-impact configuration surface; a wrong feature list changes ABI/legalization/codegen globally. Large vendor-specific lists are maintenance-heavy, especially where `!listconcat`/`!listremove` derive profiles from shared baselines.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVProfiles.td`
- Purpose/integration: TableGen definitions for named RISC-V ISA profiles and their feature bundles.
- Key symbols/config: reusable feature lists (`RVI20U32Features`, `RVA23S64Features`, `RVB23U64Features`, `RVM23U32Features`), `RISCVProfile`, `RISCVExperimentalProfile`, and exported profile features like `RVA22U64`, `RVB23S64`, `experimental-rvm23u32`.
- Core logic/deps: profiles are modeled as `SubtargetFeature`s that flip `Is<NAME>` booleans and carry an aggregate list of required extensions.
- Risks/study notes: profile definitions are purely compositional, so drift between these lists and processor defs would create confusing user-visible ISA strings. The `Experimental` bit is the only visible status marker in this file.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVPromoteConstant.cpp`
- Purpose/integration: `ModulePass` that hoists multiple illegal `double` immediates into a per-function internal global array, replacing literal uses with loads.
- Key symbols/config: `RISCVPromoteConstant`, stats `NumPromoted`/`NumPromotedUses`, dependency on `TargetPassConfig` to obtain `TargetMachine` and per-function `RISCVSubtarget`/`RISCVTargetLowering`.
- Core logic/deps: skips `optnone`, `optsize`, non-RV64-like targets lacking legal `f64`/`i64`; scans instructions for `ConstantFP` operands where `isFPImmLegal(..., f64)` is false; excludes intrinsic operands marked `ImmArg`; requires at least two distinct promotable constants; creates `.promoted_doubles.<func>` global array and caches one load per `(constant, basic block)`.
- Risks/study notes: transformation aborts on `catchswitch` because there is no safe insertion point, and does so after scanning, so partial work must remain unapplied until that point. PHI uses are handled by loading in predecessor blocks. This pass trades constant-pool references for explicit globals/loads, so code-size and placement behavior are target-sensitive.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVPushPopOptimizer.cpp`
- Purpose/integration: post-frame-lowering `MachineFunctionPass` that folds `CM_POP`/`QC_CM_POP` followed by `PseudoRET` into `POPRET`/`POPRETZ`.
- Key symbols/config: `RISCVPushPopOpt`, `isPop()`, `getPopRetOpcode()`, `usePopRet()`, `adjustRetVal()`. Enabled only when subtarget has `Zcmp` or vendor `Xqccmp`.
- Core logic/deps: `adjustRetVal()` reverse-scans the epilogue, tracking `ModifiedRegUnits` and `UsedRegUnits`, to see whether the return value is just `a0 <- x0`; if so it removes the copy and chooses the zero-return popret form. `usePopRet()` rebuilds the fused opcode and preserves variable implicit uses/defs from the POP.
- Risks/study notes: assumes the RET is the only terminator and POP immediately precedes it. The epilogue scan is deliberately narrow; any intervening `a0` use/def blocks optimization. Implicit operand copying is important because register lists are chosen later during frame lowering.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVRedundantCopyElimination.cpp`
- Purpose/integration: post-RA pass that removes redundant materialization of branch-proven values in blocks entered from conditional branches.
- Key symbols/config: `RISCVRedundantCopyElimination`, `getRequiredProperties().setNoVRegs()`, helpers `guaranteesZeroRegInBlock()` and `guaranteesRegEqualsImmInBlock()`, stat `NumCopiesRemoved`.
- Core logic/deps: for single-predecessor blocks whose predecessor ends in analyzable conditional branches, removes either `COPY x0` or immediate materializations (`ADDI rd,x0,imm`, `QC_LI`) when branch semantics already guarantee the compared register has that value on entry. Uses `TargetInstrInfo::analyzeBranch`, `MachineRegisterInfo`, and kill/live-in repair.
- Risks/study notes: only handles simple two-successor predecessor patterns and immediate compare forms explicitly listed. After erasing copies it must clear kills on the branch and through the target block prefix; liveness maintenance is the main subtlety.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVRegisterInfo.cpp`
- Purpose/integration: core `TargetRegisterInfo` implementation for RISC-V, covering CSR masks, reserved registers, frame-index elimination, stack-pointer adjustment, RVV spill lowering, debug offset encoding, and regalloc hints.
- Key symbols/config: hidden flags `riscv-disable-cost-per-use` and `riscv-disable-regalloc-hints`; constructor seeds return-address register `X1`; major entry points include `getCalleeSavedRegs()`, `getReservedRegs()`, `adjustReg()`, `eliminateFrameIndex()`, `needsFrameBaseReg()`, `getRegAllocationHints()`, `updateRegAllocHint()`, `findVRegWithEncoding()`.
- Core logic/deps: ABI/calling-conv aware CSR selection handles `GHC`, `PreserveMost`, interrupt handlers, vector-call, RVE, and floating/vector variants. `adjustReg()` materializes fixed and scalable stack offsets with special handling for VLENB, Zba shNadd, vendor `QC_E_ADDI`, and alignment-preserving split ADDIs. `lowerSegmentSpillReload()` expands synthetic RVV tuple spills/reloads into whole-register ops. `eliminateFrameIndex()` folds 12-bit offsets where legal, otherwise synthesizes address materialization and special-cases RVV spill pseudos.
- Regalloc/compression notes: reserved-register logic includes user-reserved regs, constant physregs, stack/frame/base pointers, vector CSRs, FP env regs, Graal reservations, shadow stack, and XSfmmbase tiles. `getRegAllocationHints()` adds pairing hints for Zilsd and compression/fusion-oriented two-address hints, keyed off concrete opcode patterns and physical-register classes.
- Risks/study notes: this file is densely coupled to TableGen-generated classes and subtarget feature bits; many paths depend on precise opcode semantics and immediate ranges. Frame lowering correctness, RVV scalable offsets, and liveness/kill flag handling are the highest-risk areas. The use of many target-specific heuristics means small changes can shift code size or scheduling quality broadly.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVRegisterInfo.h`
- Purpose/integration: declaration surface for `RISCVRegisterInfo` and compact metadata helpers for vector register-class TSFlags and Zilsd register-pair hint kinds.
- Key symbols/config: `RISCVRI` namespace exposes TSFlag bit layout (`IsVRegClass`, `VLMul`, `NF`) plus `RegPairOdd`/`RegPairEven`; class declares all override points implemented in the `.cpp`.
- Study notes/risks: this header defines the contract used throughout backend frame lowering and regalloc. The TSFlag encoding must stay synchronized with TableGen register-class definitions in `RISCVRegisterInfo.td`.

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVRegisterInfo.td`
- Purpose/integration: TableGen source of truth for RISC-V registers, subregister indices, register classes, vector tuple classes, special registers, and related allocation metadata.
- Key symbols/config: register builders (`RISCVReg*`, `RISCVCapReg`), subreg indices (`sub_16`, `sub_32`, `sub_vrm*`, `sub_gpr_even/odd`), GPR/FPR/YGPR/vector/tile/mask classes, cost hints (`CostPerUse`), dwarf mappings, pair registers (`GPRPair`), RVV classes (`VR`, `VRM2`, `VRN<n>M<m>`), and non-allocatable CSRs like `VL`, `VTYPE`, `FRM`, `FFLAGS`, `SSP`.
- Core logic/deps: expresses allocation order, compressibility bias, CHERI capability aliases, Zhinx-in-GPR float classes, even/odd pair structure for Zilsd, RVV LMUL/NF metadata via `TSFlags`, and large metaprogramming helpers (`NFList`, `SubRegSet`, `IndexSet`, `VRegList`, `VTupRegList`) to generate tuple register classes.
- Risks/study notes: many backend invariants depend on this file exactly matching assumptions in `RISCVRegisterInfo.cpp` and generated code. Changes here affect encoding/decoding, DWARF numbering, allocatability, register pressure, and operand class legality simultaneously; RVV tuple generation is especially subtle.
