## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrInfo.cpp`

Implements `SystemZInstrInfo`, the concrete `TargetInstrInfo` for LLVM’s SystemZ backend. This is the runtime policy layer that interprets TableGen-generated opcodes/descriptors and performs post-isel/post-RA transformations, branch analysis, register copies, stack-slot recognition, immediate folding, memory folding, predication, and instruction verification.

Important symbols and logic:
- `SystemZInstrInfo::SystemZInstrInfo`, `anchor()`: standard generated-instr-info setup with owned `SystemZRegisterInfo` and `SystemZSubtarget`.
- Pseudo expansion helpers: `splitMove`, `splitAdjDynAlloc`, `expandRIPseudo`, `expandRIEPseudo`, `expandRXYPseudo`, `expandLOCPseudo`, `expandZExtPseudo`, `expandLoadStackGuard`.
- Post-RA lowering entrypoint: `expandPostRAPseudo`, which maps many `*Mux`, `L128/ST128`, `ADJDYNALLOC`, and `LOAD_STACK_GUARD` pseudos to real instructions.
- Branch/control-flow hooks: `analyzeBranch`, `insertBranch`, `removeBranch`, `reverseBranchCondition`, `getBranchInfo`, `prepareCompareSwapOperands`.
- Select/predication hooks: `canInsertSelect`, `insertSelect`, `isPredicable`, `PredicateInstruction`, profitability heuristics for if-conversion.
- Register and stack utilities: `copyPhysReg`, `storeRegToStackSlot`, `loadRegFromStackSlot`, `isLoadFromStackSlot*`, `isStoreToStackSlot*`, `isStackSlotCopy`.
- Peephole/combine support: `foldImmediate`, `convertToThreeAddress`, `foldMemoryOperandImpl` overloads, `isAssociativeAndCommutative`, `getInverseOpcode`, `getLoadAndTest`, `getLoadAndTrap`, `getFusedCompare`.
- Encoding/ABI-sensitive helpers: `getOpcodeForOffset`, `getLoadStoreOpcodes`, `getInstSizeInBytes`, `loadImmediate`, `verifyInstruction`, `getSerializableDirectMachineOperandTargetFlags`, `getNop`.
- Local helpers carry subtle invariants: `allOnes`, `interpretAndImmediate`, `transferDeadCC`, `transferMIFlag`, `isSimpleBD12Move`.

Dependencies and integration:
- Depends heavily on LLVM CodeGen state: `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `MachineFrameInfo`, `MachineRegisterInfo`, `LiveVariables`, `LiveIntervals`, `VirtRegMap`, `MachineMemOperand`.
- Uses target-specific metadata from generated instruction descriptors (`TSFlags`) and helper APIs in `SystemZ`, `SystemZII`, and `SystemZRegisterInfo`.
- Integrates directly with register allocation, post-RA pseudo expansion, branch folding, peephole optimization, machine combiner, if-conversion, and stack-frame lowering.

Risks and edge cases:
- Condition-code liveness is a recurring hazard. Several transforms guard or transfer dead/live CC state explicitly; regressions here can silently miscompile branches/traps/selects.
- `splitMove` and `copyPhysReg` depend on correct subregister and kill/undef handling for GR128/FP128/VR128 moves; bad flag propagation can corrupt liveness.
- `foldMemoryOperandImpl` is dense and highly legality-sensitive: frame size, access width, volatile/atomic memory, VRM mappings, compare commuting, and fused FP constraints all matter.
- `getOpcodeForOffset` embeds displacement-range and physical-register-class fallback logic; wrong selection breaks encoding or picks FP opcodes for vector-allocated physregs incorrectly.
- `prepareCompareSwapOperands` rewrites all downstream CC-mask users and assumes they can be fully discovered within/local-to liveness rules.

Study notes:
- Read `expandPostRAPseudo`, `copyPhysReg`, and both `foldMemoryOperandImpl` overloads first; they expose most backend-specific policy.
- Track how `TSFlags` from `.td` definitions drive runtime behavior (`SimpleBDXLoad`, `Has20BitOffset`, `CCMaskFirst`, `Is128Bit`, etc.).
- Watch how this file distinguishes pre- and post-frame-index-elimination stack-slot queries.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrInfo.h`

Declares the public and private interface for SystemZ instruction-info services. It is the contract between generic LLVM codegen and the SystemZ backend’s instruction semantics, plus the central definition of SystemZ-specific `TSFlags`, branch metadata, fused-compare classification, and serializable operand flags.

Important symbols and configuration:
- `namespace SystemZII` bitflags define instruction descriptor metadata consumed by `.cpp`:
  - memory-shape flags: `SimpleBDXLoad`, `SimpleBDXStore`, `Has20BitOffset`, `HasIndex`, `Is128Bit`
  - semantic flags: `CCMaskFirst`, `CCMaskLast`, `IsLogical`, `CCIfNoSignedWrap`
  - packed fields with extractors: `AccessSizeMask`, `CCValuesMask`, `CompareZeroCCMaskMask`
- `SystemZII::BranchType` and `SystemZII::Branch`: compact representation used by branch analysis/insertion.
- `SystemZII::FusedCompareType`: categories for compare+branch/return/sibcall/trap instruction selection.
- `namespace SystemZ` declarations: `getTwoOperandOpcode`, `getTargetMemOpcode`, `reverseCCMask`, and block-splitting helpers.
- `class SystemZInstrInfo`:
  - owns `SystemZRegisterInfo RI` and references `SystemZSubtarget`.
  - declares pseudo-expansion helpers and all `TargetInstrInfo` overrides.
  - exposes target-specific helpers like `getOpcodeForOffset`, `getLoadAndTest`, `getFusedCompare`, `prepareCompareSwapOperands`, `loadImmediate`, and target-flag serialization.

Dependencies and integration:
- Includes `SystemZ.h`, `SystemZRegisterInfo.h`, generated `SystemZGenInstrInfo.inc`, and LLVM machine-codegen headers.
- Serves as the bridge between TableGen-generated opcode/descriptor data and generic passes that call `TargetInstrInfo`.

Risks and edge cases:
- The `TSFlags` layout is an ABI of sorts between `.td` instruction definitions and C++ consumers; bit changes must stay synchronized with all readers.
- `Branch` assumes target operands are either MBB or register/null; misuse in new branch forms could break analysis paths.
- `getOpcodeForOffset`/`getFusedCompare`/`prepareCompareSwapOperands` expose backend policy that is easy to call incorrectly if new opcodes are added without updating the implementation.

Study notes:
- Treat this header as the map for the `.cpp` file: every major runtime transform is declared here.
- The `SystemZII` enums are especially important because many `.td` `let` properties become these bits and drive later transformations.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrInfo.td`

Primary TableGen source for non-system SystemZ instructions. It defines instruction forms, predicates, pseudo ops, aliases, patterns, scheduling-relevant flags, condition-code behavior, load/store classes, and many assembler/disassembler-only aliases. It is the declarative source that generates opcode enums/descriptors consumed by `SystemZInstrInfo.cpp`.

Important symbols and configuration:
- Subtarget predicates like `IsTargetXPLINK64`, `IsTargetELF`, and many `Feature*` predicates gate instruction availability.
- Pseudos with custom inserters or post-RA expansion:
  - stack/call: `ADJCALLSTACKDOWN`, `ADJCALLSTACKUP`, `ADJDYNALLOC`, `PROBED_ALLOCA`, `PROBED_STACKALLOC`, `XPLINK_STACKALLOC`
  - data-movement helpers: `PAIR128`, `ZEXT128`, `AEXT128`, `LOAD_STACK_GUARD`-related machinery via opcode definitions used in C++
  - EH/transaction/atomic pseudos such as `EH_SjLj_*`, `ATOMIC_CMP_SWAPW`, `TBEGIN_nofloat`
- Branch/call/return families:
  - raw and mnemonic conditional branches (`BRC`, `BRCL`, `BC*`, `J*`)
  - fused compare-and-branch/return/call/trap forms (`CRJ`, `CGRJ`, `CRBCall`, `CRT`, etc.)
  - ELF vs XPLink call/return differences (`CallBRASL` vs `CallBRASL_XPLINK64`, `Return` vs `Return_XPLINK`)
- Rich register/memory instruction inventory:
  - load/store and conditional load/store/select forms
  - high-word (`GRH32`) and mux pseudos (`LMux`, `LHIMux`, `RISBMux`, etc.) that the C++ file later legalizes
  - logical/arithmetic ops with explicit CC metadata and memory-foldable forms
- Critical per-instruction properties used later by C++:
  - `SimpleBDXLoad`, `SimpleBDXStore`, `Has20BitOffset`, `HasIndex`, `Is128Bit`
  - `Defs = [CC]`, `CCValues`, `CompareZeroCCMask`, `CCMaskFirst`
  - `isMoveReg`, `isMoveImm`, `isReMaterializable`, `isConvertibleToThreeAddress`, `canFoldAsLoad`
- Extensive DAG patterns and peepholes encode instruction selection preferences, including immediate forms, block ops (`MVC/NC/OC/XC`), rotate-select idioms, compare/trap fusion, and shift masking.

Dependencies and integration:
- Feeds generated files like `SystemZGenInstrInfo.inc`; the runtime C++ logic depends on opcode names, register classes, and TSFlags defined here.
- Connects SelectionDAG patterns to machine instructions and informs later machine passes through descriptor flags.

Risks and edge cases:
- Many pseudos require matching C++ expansion paths; adding/modifying a `*Mux`, `L128/ST128`, or custom-inserter pseudo without updating `expandPostRAPseudo` or custom inserters will break lowering.
- CC semantics are encoded declaratively and assumed by later combine/branch logic; incorrect `CCValues`, `CompareZeroCCMask`, or `Defs=[CC]` will mislead optimizations.
- ELF/XPLink split and feature-gated variants create target-ABI sensitivity; accidental pattern sharing across predicates could select invalid calling forms.
- Memory-fold and displacement-pair behavior rely on matching flags here with helper logic in C++.

Study notes:
- For backend behavior, correlate `.td` definitions with C++ switch statements in `expandPostRAPseudo`, `getBranchInfo`, `getLoadStoreOpcodes`, and `foldMemoryOperandImpl`.
- Focus first on mux pseudos, branch families, CC metadata, and load/store definitions; those are the main hooks used by runtime code.

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrSystem.td`

TableGen definitions for privileged/system-level SystemZ instructions intended mainly for assembler/disassembler support rather than normal LLVM code generation. The file models PSW/control-register/storage-key/DAT/I/O/timing/system-service instructions with side-effect-heavy descriptors.

Important symbols and configuration:
- Almost all definitions use `hasSideEffects = 1`; many also declare `Defs = [CC]`, `Uses = [...]`, `mayLoad`, or `mayStore` to reflect architectural effects.
- Major categories:
  - PSW/system-mask: `EPSW`, `LPSW`, `LPSWE`, `SSM`, `STNSM`, `STOSM`
  - control and prefix registers: `LCTL/G`, `STCTL/G`, `SPX`, `STPX`
  - storage-key / real-memory / DAT: `ISKE`, `SSKE`, `IPTE`, `IDTE`, `CRDTE`, `LPTEA`, `LRA/LRAG`, `LURA/LURAG`
  - memory movement across address spaces: `MVCK`, `MVCP`, `MVCS`, `MVCOS`, `MVPG`
  - linkage/address-space control: `LASP`, `PC`, `PR`, `PT/PTI`, `BAKR`, `ESTA`
  - timing/CPU facility: `PTFF`, `SCK*`, `STCK*`, `STIDP`, `STFLE`, `QPACI`
  - I/O/channel subsystem: `CSCH`, `HSCH`, `MSCH`, `SSCH`, `TSCH`, `TPI`
  - supervisor/diagnostic/trap/system service: `SVC`, `MC`, `DIAG`, `TRACE`, `TRAP2`, `TRAP4`, `SIGP`, `SIE`
- Feature predicates gate architecture extensions, e.g. `FeatureBEAREnhancement`, `FeatureEnhancedDAT2`, `FeatureProcessorActivityInstrumentation`, `FeatureTestPendingExternalInterruption`.

Dependencies and integration:
- Uses common instruction-form multiclasses/macros defined elsewhere in the SystemZ backend.
- Not referenced by the provided C++ file for normal lowering; its main integration role is generated assembler/disassembler support and accurate opcode metadata for system instructions.

Risks and edge cases:
- Because these are mostly assembler-facing, the biggest risk is descriptor accuracy: missing side effects, wrong `Uses`/`Defs`, or bad feature predicates could enable unsafe motion or invalid assembly acceptance.
- Some instructions have zero/variable storage lengths (`STSI`, `STFLE`, etc.); correctness depends on the underlying form classes encoding them properly.
- Privileged/semi-privileged instructions are easy to overlook in generic passes; conservative metadata here is important.

Study notes:
- Read this as a catalog, not as an optimization file.
- The repeated `hasSideEffects`, `mayLoad`, `mayStore`, and explicit CC/register clobbers are the key data: they tell LLVM not to treat these like ordinary arithmetic instructions.
