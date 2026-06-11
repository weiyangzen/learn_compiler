## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64InstrInfo.cpp`

**Purpose:** Implements much of LLVM’s AArch64 `TargetInstrInfo` behavior: instruction sizing, branch analysis and insertion, select lowering, compare optimization, load/store addressing analysis, stack slot spill/fill emission, physical register copies, frame-offset rewriting, CFI generation, and machine-combiner hooks.

**Important symbols and configuration:**
- `AArch64InstrInfo::AArch64InstrInfo` wires generated instruction info with `AArch64RegisterInfo` and subtarget state.
- Hidden debug options restrict branch displacement/search behavior: `aarch64-cb-offset-bits`, `aarch64-tbz-offset-bits`, `aarch64-cbz-offset-bits`, `aarch64-bcc-offset-bits`, `aarch64-b-offset-bits`, `aarch64-search-limit`.
- `getInstSizeInBytes` handles inline asm, meta instructions, stackmap/patchpoint/statepoint, XRay patchable sleds, `MOVaddr`, `MOVi*imm`, bundles, tail-call return signing, and LFI rewrite size overrides.
- Branch helpers include `parseCondBranch`, `getBranchDisplacementBits`, `analyzeBranch`, `analyzeBranchPredicate`, `reverseBranchCondition`, `insertBranch`, `removeBranch`, `insertIndirectBranch`, and `optimizeTerminators`.
- Compare/flags logic centers on `analyzeCompare`, `optimizeCompareInstr`, `substituteCmpToZero`, `removeCmpToZeroOrOne`, `optimizePTestInstr`, `examineCFlagsUse`, `sForm`, `convertToNonFlagSettingOpc`, and `convertToFlagSettingOpc`.
- Memory/addressing utilities include `getMemOpInfo`, `getMemOperandWithOffsetWidth`, `getLoadStoreImmIdx`, `getUnscaledLdSt`, `canFoldIntoAddrMode`, `emitLdStWithAddr`, `shouldClusterMemOps`, and frame-index helpers `isAArch64FrameOffsetLegal` / `rewriteAArch64FrameIndex`.
- Register movement/spill code is implemented through `copyPhysReg`, tuple copy helpers, `storeRegToStackSlot`, and `loadRegFromStackSlot`.
- Frame and unwind support includes `emitFrameOffset`, `createDefCFA`, `createCFAOffset`, scalable-stack decomposition helpers, and Windows SEH pseudo recognition.

**Dependencies and local integration:**
- Depends heavily on LLVM CodeGen types: `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `MachineRegisterInfo`, `MachineFrameInfo`, `MachineMemOperand`, `TargetRegisterInfo`, `TargetInstrInfo`, `RegScavenger`, and stackmap/patchpoint operand helpers.
- Uses AArch64-specific generated and target headers: `AArch64GenInstrInfo.inc`, `AArch64InstrInfo.h`, `AArch64Subtarget`, `AArch64MachineFunctionInfo`, `AArch64ExpandImm`, `AArch64PointerAuth`, `AArch64AddressingModes`, and register/opcode namespaces.
- Integrates with LLVM passes that need target hooks: branch folding, if-conversion/select insertion, register allocation spill/fill, post-RA pseudo expansion, prologue/epilogue insertion, machine combiner, load/store pairing, CFI/SEH emission, and frame-index elimination.

**Behavioral notes:**
- Branch condition encoding uses `Cond[0] == -1` to distinguish folded compare-and-branch forms from normal `Bcc`; later functions depend on that exact operand layout.
- Long branch insertion prefers plain `B` with linker thunking when `X16` is free, may use a scavenged GPR in cold non-BTI blocks, and otherwise spills `X16`; it rejects red-zone cases.
- Select insertion can expand `cbz/tbz/cb` conditions into explicit compares/tests, then emit `csel/fcsel`; simple `+1`, `~x`, and `-x` producers can fold into `csinc/csinv/csneg`.
- PTEST optimization is conservative around NZCV liveness and element-size semantics, especially for SVE predicate-producing instructions.
- Load/store pairing is guarded by volatility, memory operand flags (`MOSuppressPair`, `MOStridedAccess`), Windows CFI frame setup/destroy constraints, subtarget performance flags, endian/SVE vector-size constraints, opcode compatibility, and offset legality.
- Stack/frame offset logic supports fixed and scalable offsets, including SVE predicate/data vector decomposition and DWARF expressions involving `VG`.

**Risks and sharp edges:**
- Many opcode tables are hand-maintained switch lists; missing new opcodes can silently block optimizations or hit `llvm_unreachable`.
- Instruction-size estimates must remain synchronized with pseudo expansion and LFI rewriting.
- NZCV transformations are correctness-sensitive: flag liveness, dead defs, branch/select condition operands, and intervening flag users/defs must stay exact.
- Address folding deliberately avoids changes that could prevent later `LDP/STP` formation or trigger slow subtarget-specific forms.
- Register copies in SME streaming regions avoid NEON unless SME-FA64 permits it; wrong availability checks could emit illegal instructions.
- Frame and unwind code mixes DWARF CFI, Windows SEH, scalable vector stack offsets, and SP alignment constraints, making regressions ABI-visible.

**Study notes:**
- Read this file alongside `AArch64InstrInfo.h`, TableGen opcode definitions, and frame-lowering code to understand operand indices and pseudo expansion contracts.
- For debugging branch behavior, trace `analyzeBranch` → `parseCondBranch` → `insertBranch` / `reverseBranchCondition`.
- For memory optimization issues, start with `getMemOpInfo`, then check `isCandidateToMergeOrPair`, `shouldClusterMemOps`, and `canFoldIntoAddrMode`.
- For ABI/unwind issues, focus on `emitFrameOffset`, `createDefCFA`, `createCFAOffset`, SEH pseudo handling, and stack protector expansion in `expandPostRAPseudo`.
- This chunk ends mid-`getAccumulationStartOpcode`; later accumulation/machine-combiner behavior is not visible here.
