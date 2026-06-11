## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64InstructionSelector.cpp`

Partial view of LLVM’s AArch64 GlobalISel instruction selector. This file bridges generic `G_*` Machine IR into AArch64 opcodes, mixing TableGen-generated matching (`AArch64GenGlobalISel.inc`, `selectImpl`) with a large amount of hand-written fallback and optimization logic for cases the importer cannot express well.

**Purpose**
- Implements `AArch64InstructionSelector : InstructionSelector` for AArch64 GlobalISel.
- Performs three phases visible here: `preISelLower()` rewrites generic MIR into selector-friendly forms, `earlySelect()` handles profitable/manual patterns before TableGen, and `select()` does the main opcode selection plus many custom fallbacks.
- Handles scalar ALU, compares/branches, copies/extends/truncs, loads/stores, vector build/extract/shuffle ops, varargs setup, jump tables, TLS, pointer authentication, MOPS pseudos, and many AArch64 NEON intrinsics.

**Important symbols / configuration**
- Core members: `TM`, `STI`, `TII`, `TRI`, `RBI`, cached `MFReturnAddr`, and shared `MachineIRBuilder MIB`.
- `setupMF()` caches whether non-flag-setting conditional branches are allowed via `ProduceNonFlagSettingCondBr`, disabled under `SpeculativeLoadHardening`.
- Generated matcher integration:
  - `GET_GLOBALISEL_*` macros include predicates, temporaries, and `selectImpl`.
  - `selectImpl()` is the TableGen matcher; hand-written code wraps around it.
- Key helpers:
  - Register-class/bank mapping: `getRegClassForTypeOnBank`, `getMinClassForRegBank`, `getSubRegForClass`, `getMinSizeForRegBank`.
  - Copy/register repair: `selectCopy`, `copySubReg`, `getRegClassesForCopy`.
  - Compare/branch lowering: `emitCMP/CMN/TST`, `emitIntegerCompare`, `emitFPCompare`, `emitSelect`, `emitCSINC`, `emitCBZ`, `emitTestBit`.
  - Vector materialization and lane ops: `emitScalarToVector`, `emitNarrowVector`, `emitExtractVectorElt`, `emitLaneInsert`, `emitVectorConcat`, `emitConstantVector`.
  - Constant pool handling: `emitConstantPoolEntry`, `emitLoadFromConstantPool`.
- Visible target/config special cases:
  - Rejects `requiresStrictAlign()`.
  - Many paths assume addrspace(0), mostly 64-bit pointers.
  - Code model branches: `Small`, `Tiny`, `Large`.
  - Platform/ABI branches: Darwin vs AAPCS varargs, Mach-O TLS, Win64 calling-conv checks, ELF/Mach-O pointer-auth lowering.
  - Feature gates: `MOPS`, `FullFP16`, `RCPC`, `PAuth`, checked pointer arithmetic preservation.

**Dependencies**
- Tight coupling to LLVM CodeGen GlobalISel infrastructure: `MachineInstr`, `MachineIRBuilder`, `MachineRegisterInfo`, `GISelValueTracking`, `MIPatternMatch`, `GenericMachineInstrs`.
- AArch64 backend dependencies: `AArch64InstrInfo`, `AArch64RegisterInfo`, `AArch64RegisterBankInfo`, `AArch64Subtarget`, `AArch64AddressingModes`, target-specific pseudo/opcode enums.
- Uses IR-side constants/types/intrinsics for constant folding and intrinsic dispatch.
- Depends on helper utilities from `AArch64GlobalISelUtils.h` for constant/discriminator extraction and value tracking.

**Integration role**
- This is the backend choke point after legalization/regbankselect for AArch64 GlobalISel.
- It expects legal-ish MIR plus bank/type information, then constrains registers and replaces generic ops with concrete target instructions or pseudos for later expansion.
- It collaborates with later passes by intentionally emitting pseudos such as `MOVaddr`, `LOADgot`, `BR_JumpTable`, `MOPSMemory*Pseudo`, and pointer-auth pseudos instead of always fully lowering immediately.
- Many routines are profitability/legality shims compensating for gaps in imported SelectionDAG/TableGen patterns.

**Behavior and patterns worth studying**
- `select()` order matters:
  1. handle already-selected / PHI / COPY / debug cases,
  2. `preISelLower()`,
  3. `earlySelect()`,
  4. `selectImpl()`,
  5. hand-written opcode switch fallback.
- `preISelLower()` rewrites pointer-typed constants/loads/stores/dup/insert-vector-elt to integer forms to reuse existing patterns; also converts some `G_PTR_ADD` into `G_ADD`.
- `earlySelect()` contains high-value peepholes:
  - zero constants to `COPY WZR/XZR`,
  - `G_SHL` immediate to `UBFM`,
  - boolean-add compare folding to `CSINC`,
  - bitfield insert via `BFM`,
  - `G_FENCE` to `MEMBARRIER`/`DMB`.
- Branch selection is heavily optimized:
  - `G_BRCOND` tries to use feeding `G_ICMP`/`G_FCMP`.
  - Can emit `TBZ/TBNZ` or `CBZ/CBNZ` when SLH permits.
  - Falls back to compare + `Bcc`, or `ANDS`/`Bcc` for raw boolean conditions.
- Vector handling is largely manual and uses constant-pool loads, tuple-building (`REG_SEQUENCE`), lane inserts/extracts, and NEON-specific opcode tables.
- Intrinsic lowering is extensive, especially structured NEON loads/stores (`ld1/2/3/4*`, lane forms, replicate forms), plus pointer-auth and return/frame address intrinsics.

**Risks / limitations visible in this chunk**
- Highly stateful and monolithic: correctness depends on `MIB` insertion point/state, bank/type mutations, and recursive selection (`selectAndRestoreState`).
- Many silent `return false` paths mean unsupported MIR falls through to selector failure rather than graceful recovery.
- Numerous hard assumptions:
  - same-bank operands for many ops,
  - scalar width in `{32,64}` for many helpers,
  - fixed pointer/address-space expectations,
  - vector support often capped at 128 bits or specific lane widths.
- Debug-only assertions enforce invariants that production builds may rely on implicitly.
- Some transforms mutate MIR types/opcodes before full selection (`preISelLower`), which is powerful but risky if downstream assumptions drift.
- The file mixes legality, profitability, ABI, security, and code-model concerns; regression surface is broad.
- This chunk ends inside `selectPtrAuthGlobalValue`, so pointer-auth global lowering logic is incomplete here.

**Study notes**
- Read this as “TableGen matcher plus escape hatches,” not as a pure hand-written selector.
- Good anchor functions for understanding control flow: `setupMF()`, `preISelLower()`, `earlySelect()`, `select()`, `selectCopy()`, `selectCompareBranch()`.
- For AArch64 idioms, trace emitted helpers:
  - compare/select: `emitIntegerCompare`, `emitSelect`, `emitCSINC`
  - bit tests: `emitTestBit`, `getTestBitReg`
  - vector constants/builds: `emitConstantVector`, `selectBuildVector`
  - load/store addressing: `selectLoadStoreUIOp`, `selectAddrModeIndexed`
- Much of the complexity comes from preserving profitable AArch64 idioms that generic MIR does not model directly.
