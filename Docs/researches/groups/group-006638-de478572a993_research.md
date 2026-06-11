## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaAsmPrinter.cpp`
- Purpose: lowers Xtensa `MachineInstr`/constant-pool state into MC layer objects and GAS-style assembly output. Special-cases `BR_JT` into `JX`, and emits literal-pool entries via `XtensaTargetStreamer`.
- Important symbols: `emitInstruction`, `emitConstantPool`, `emitMachineConstantPoolEntry`, `LowerSymbolOperand`, `lowerOperand`, `lowerToMCInst`, `PrintAsmMemoryOperand`. `getModifierSpecifier` maps `XtensaCP::TPOFF` to MC symbol specifier.
- Dependencies: `XtensaInstPrinter`, `XtensaTargetStreamer`, `XtensaConstantPoolValue` hierarchy, `AsmPrinter` helpers like `GetCPISymbol`, `GetJTISymbol`, `lowerConstant`, `getSymbol`.
- Integration role: final backend emission step for codegen decisions made in lowering/branch relaxation/constant-pool construction. TLS and long-call constant-pool entries only become real assembly here.
- Risks: operand lowering assumes symbol offsets are non-negative; unknown operand kinds and bad CP modifiers are fatal; inline asm memory printing assumes `(base reg, imm)` operand pairs only; modifier handling rewrites symbol names by string concatenation, so naming consistency matters.
- Study notes: trace `LowerGlobalAddress`/`LowerJumpTable`/TLS lowering into `emitMachineConstantPoolValue`; note the literal section is selected from `SectionForGlobal(&F, TM)` rather than a dedicated literal section here.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaAsmPrinter.h`
- Declares the Xtensa-specific `AsmPrinter` subclass and the backend-facing lowering surface from `MachineOperand`/`MachineInstr` to MC.
- Key API: `emitInstruction`, `emitConstantPool`, `emitMachineConstantPoolValue`, `PrintAsmOperand`, `PrintAsmMemoryOperand`, `LowerSymbolOperand`, `lowerOperand`, `lowerToMCInst`.
- Dependencies: inherits LLVM `AsmPrinter`; stores `MCSubtargetInfo` pointer from `TargetMachine`.
- Integration role: public contract used by target registration (`LLVMInitializeXtensaAsmPrinter`) and by generic asm-printing infrastructure.
- Risk/study note: `STI` is stored but unused in the visible implementation, suggesting either future feature gating or dead state.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaCallingConv.td`
- Purpose: TableGen ABI description for returns and callee-saved sets in normal and windowed Xtensa ABIs.
- Important definitions: `RetCC_Xtensa`, `CSR_Xtensa`, `RetCCW8_Xtensa`, `CSRW8_Xtensa`. Normal returns use `A2-A5`; windowed returns use `A10-A13`; `i64` uses register pairs with shadow registers.
- Dependencies: consumed by generated calling-convention code (`XtensaGenCallingConv.inc`) and register save lists/masks used from register info.
- Integration role: shapes `AnalyzeReturn`/`AnalyzeCallResult` behavior and preserved-register masks across the backend.
- Risks: comments say “first two return values” but lists four registers; `RetCCW8_Xtensa` lacks visible `f32` handling unlike base ABI, so float return behavior depends on other lowering choices.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaConstantPoolValue.cpp`
- Implements Xtensa machine constant-pool payload types for symbols, block addresses, MBBs, and jump tables.
- Important symbols: base `XtensaConstantPoolValue`, subclass factories `Create`, `getModifierText`, `getExistingMachineCPValue`, `hasSameValue`, `addSelectionDAGCSEId`, `print`.
- Dependencies: LLVM `MachineConstantPool`, `FoldingSetNodeID`, IR `Constant`/`BlockAddress`, `MachineBasicBlock`.
- Integration role: bridges lowering code that wants target-specific constant-pool semantics with asm printer emission of literal entries.
- Risks: base `print` is empty, so dumps are weak; `XtensaConstantPoolMBB` and `XtensaConstantPoolJumpTable` constructors ignore passed IDs and hardcode label id `0`, which may undermine equality/CSE semantics if label identity is intended; base `getExistingMachineCPValue` is fatal if called directly.
- Study notes: equality is split between subtype payload equality and base `LabelId`/`Modifier`; understand whether `LabelId` is supposed to identify load sites or pool entries, because reuse logic currently includes it.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaConstantPoolValue.h`
- Declares the target-specific constant-pool class hierarchy and Xtensa modifier/kind enums.
- Important definitions: `XtensaCPKind`, `XtensaCPModifier`, base accessors like `isExtSymbol`, `isBlockAddress`, `equals`, `getModifierText`, plus subclasses `XtensaConstantPoolConstant`, `XtensaConstantPoolSymbol`, `XtensaConstantPoolMBB`, `XtensaConstantPoolJumpTable`.
- Dependencies: extends LLVM `MachineConstantPoolValue`; template helper `getExistingMachineCPValueImpl` scans the pool for deduplication.
- Integration role: shared data model for `XtensaISelLowering`, branch relaxation, and `XtensaAsmPrinter`.
- Risks: `equals` includes `LabelId`, making deduplication sensitive to per-use labels; `isPrivateLinkage()` is non-const; comments describe PC-relative loads broadly, but subclasses include more than just PC-relative constants.
- Study notes: follow `classof` predicates and `equals` methods to see how TableGen/SelectionDAG-created CP objects are meant to be uniqued.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaDSPInstrInfo.td`
- Purpose: declarative DSP/MAC16 instruction set extension definitions.
- Important symbols/config: families for `UMUL_*`, `MUL_*`, `MULA_*`, `MULS_*`, load-combine forms like `MULA_DA_*_LDINC/LDDEC`, and plain `LDINC`/`LDDEC`. Most require `HasMAC16`.
- Dependencies: builds on generic format classes like `RRR_Inst` and register classes such as `AR`, `MR`, `MR01`, `MR23`, plus special defs/uses of `M1`, `M2`, `ACCLO`, `ACCHI`.
- Integration role: extends the instruction set available to instruction selection/assembly when the MAC16 feature is enabled.
- Risks: many instructions define accumulator side effects explicitly; wrong `Uses`/`Defs` would silently miscompile around accumulator liveness. Some operands are encoded by manually packing bitfields (`r`, `t`) rather than by direct operand mapping.
- Study notes: compare the `*_AA`, `*_AD`, `*_DA`, `*_DD` families to understand operand-lane encoding and accumulator dependence.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaFeatures.td`
- Declares Xtensa subtarget features and derived predicates for ISA options, interrupts, caches, atomics, TLS, and misc extensions.
- Important symbols: `FeatureDensity`, `FeatureSingleFloat`, `FeatureWindowed`, `FeatureMAC16`, `FeatureTHREADPTR`, `FeatureS32C1I`, `FeatureForcedAtomics`, `HasAtomicLdSt`, and per-level interrupt/timer features.
- Dependencies: these `SubtargetFeature`/`Predicate` definitions are consumed by generated subtarget code and instruction predicates in `.td` files.
- Integration role: central feature gating for instruction availability, ABI variants, atomics, TLS lowering, and processor definitions.
- Risks: `FeatureForcedAtomics` explicitly states ABI incompatibility across boundaries; `HasAtomicLdSt` broadens atomic load/store legality without necessarily enabling CAS; feature names must match subtarget accessor methods exactly.
- Study notes: start here when a pattern/instruction is guarded by `Requires<[...]>`; it defines the architectural contract for almost every other Xtensa TableGen file.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaFrameLowering.cpp`
- Purpose: implements prologue/epilogue generation, call-frame pseudo elimination, callee-save handling, and scavenging-slot setup.
- Important symbols: `emitPrologue`, `emitEpilogue`, `spillCalleeSavedRegisters`, `restoreCalleeSavedRegisters`, `determineCalleeSaves`, `processFunctionBeforeFrameFinalized`. Constants: `UNITS_PER_WORD`, `MIN_FRAME_SIZE`.
- Dependencies: `XtensaInstrInfo`, `XtensaRegisterInfo`, `XtensaMachineFunctionInfo`, `XtensaSubtarget`, LLVM CFI machinery.
- Integration role: realizes ABI differences between call0 and windowed ABIs. Windowed mode uses `ENTRY`, `MOVSP`, optional extra alignment fixup, and sometimes saves the frame register in `A8`.
- Risks: stack size/object offsets are rewritten after prologue decisions, so any consumer assuming original offsets will break; windowed large-frame path hardcodes `A8` temp usage; code asserts shrink-wrapping is unsupported; alignment logic depends on over-allocation by `MaxAlignment`.
- Study notes: read together with `XtensaRegisterInfo::getFrameRegister` and `XtensaISelLowering::LowerDYNAMIC_STACKALLOC`; varargs/frame-address behavior depends on whether FP is forced.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaFrameLowering.h`
- Declares Xtensa frame lowering hooks over LLVM `TargetFrameLowering`.
- Key API: prologue/epilogue emission, call-frame pseudo elimination, spill/restore overrides, callee-save selection, pre-finalization processing, and `hasFPImpl`.
- Dependencies: stores subtarget, instr info, and register info references/pointers.
- Integration role: the per-target stack/ABI policy object used throughout prolog/epilog insertion and PEI.
- Study note: visible interface makes clear this target needs custom scavenging and callee-save logic, not just stack adjustments.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaISelDAGToDAG.cpp`
- Purpose: DAG-to-DAG selector with custom address-mode matching and a few manual opcode selections around shifts and funnel-shift-like operations.
- Important symbols: `XtensaDAGToDAGISel`, `selectMemRegAddr`, `selectMemRegAddrISH1/2/4`, `Select`, `SelectInlineAsmMemoryOperand`. Uses generated matcher `XtensaGenDAGISel.inc`.
- Dependencies: `SelectionDAGISel`, `XtensaSubtarget`, target opcodes `SSL/SSR/SLL/SRL/SRA/SRC/EXTUI`, and helper `Xtensa::isValidAddrOffset`.
- Integration role: turns legalized DAG nodes into concrete machine nodes when patterns alone are insufficient, especially variable shifts and base+offset memory addressing.
- Risks: PIC is only diagnosed, not supported; target external/global addresses are rejected by memory selector; `SRL` constant handling prefers `EXTUI` for shifts outside 0..15, so correctness depends on that transform.
- Study notes: the memory selector is simple: FI, base+const if offset encodes, else base with zero offset. That constraint feeds almost all load/store patterns.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaISelLowering.cpp`
- Core lowering file: configures legal/expand/custom actions, calling conventions, custom DAG lowering, varargs, select expansion, volatile memory barriers, TLS, jump tables, and atomic pseudo insertion.
- Important symbols/config:
  - Constructor legalizes based on features: floats, boolean regs, `Mul32`, `Div32`, `MINMAX`, `S32C1I`, `THREADPTR`, etc.
  - ABI/calls: `CC_Xtensa_Custom`, `LowerFormalArguments`, `LowerCall`, `LowerReturn`, `toCallerWindow`, long-call path via constant-pool load.
  - Address-like lowering: `LowerImmediate`, `LowerGlobalAddress`, `LowerGlobalTLSAddress`, `LowerBlockAddress`, `LowerJumpTable`, `LowerConstantPool`, `getAddrPCRel`.
  - Control/data ops: `LowerSELECT_CC`, `LowerBR_JT`, `LowerSHIFT*Parts`, `LowerVASTART/VAARG/VACOPY`, `EmitInstrWithCustomInserter`.
- Dependencies: `XtensaConstantPoolValue`, `XtensaMachineFunctionInfo`, `XtensaSelectionDAGInfo`, generated calling-conv tables, and many custom ISD ops from `XtensaOperators.td`.
- Integration role: this is the semantic center of the backend. It connects IR-level operations and ABI requirements to target-specific DAG nodes and pseudos later materialized by instruction selection/custom inserters/asm printer.
- Risks:
  - `isLongCall` always returns true, so all direct calls are forced through literal-pool indirection.
  - `LowerConstantPool` rejects machine CP entries outright, so only generic constants flow through that path.
  - TLS only supports emulated, local-exec, and initial-exec; otherwise emits diagnostics/poison.
  - `LowerVAARG` logic is subtle and ABI-specific; off-by-one/alignment bugs here would be hard to notice.
  - Volatile load/store handling inserts `MEMW` broadly, including empty memoperand cases.
- Study notes: follow one end-to-end flow such as external call or TLS global: lowering creates `XtensaConstantPoolValue`, asm printer emits literal, and loads use `PCREL_WRAPPER`/`L32R`.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaISelLowering.h`
- Declares the Xtensa `TargetLowering` specialization and all custom-lowering entry points.
- Key API areas: constraint handling for inline asm, formal args/calls/returns, custom operation lowering, atomic expansion policy, custom inserter dispatch, and helper methods for address-like lowering and multiword shifts.
- Dependencies: LLVM `TargetLowering`, `SelectionDAG`, `CallingConvLower`.
- Integration role: defines the public surface consumed by legalizer/isel; the `.cpp` file provides the target’s main lowering semantics.
- Study note: method list maps closely to the non-TableGen backend responsibilities; useful as an index before reading the implementation.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaInstrFormats.td`
- Purpose: reusable TableGen instruction encoding format classes for 16-bit and 24-bit Xtensa instructions plus pseudos.
- Important definitions: `XtensaInst`, `XtensaInst24`, `XtensaInst16`, encoding families like `RRR_Inst`, `RRI4_Inst`, `RRI8_Inst`, `RI16_Inst`, `CALL_Inst`, `CALLX_Inst`, `BRI8_Inst`, `BRI12_Inst`, `RRRN_Inst`, `RI7_Inst`, `RI6_Inst`, and `Pseudo`.
- Dependencies: all other Xtensa instruction `.td` files build on these classes.
- Integration role: centralizes bitfield layouts, instruction sizes, and the default density predicate for 16-bit encodings.
- Risks: encoding fields are low-level and hand-mapped; a bad bit slice here corrupts every instruction built on that class. `XtensaInst16` unconditionally adds `HasDensity`, so using it in a non-density instruction would be wrong by construction.
- Study notes: understand these classes before reading instruction definitions; most per-instruction code only sets operand aliases and a few bitfields.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaInstrInfo.cpp`
- Implements `TargetInstrInfo` behavior: stack slot recognition, stack-pointer adjustment, physreg copies, load/store opcode choice, immediate materialization, and branch analysis/insertion/relaxation helpers.
- Important symbols:
  - `adjustStackPtr` uses `ADDI` when possible, otherwise `loadImmediate` + `ADD`, then `MOVSP` or `OR` depending on ABI.
  - `loadImmediate` selects `MOVI`, `ADDMI`, or `L32R` constant-pool load.
  - Branch utilities: `reverseBranchCondition`, `getBranchDestBlock`, `isBranchOffsetInRange`, `analyzeBranch`, `insertBranch`, `insertIndirectBranch`, `insertConstBranchAtInst`, `isBranch`.
- Dependencies: generated `XtensaGenInstrInfo.inc`, `XtensaMachineFunctionInfo`, `MachineConstantPool`, `RegisterScavenger`.
- Integration role: executable policy layer for frame lowering, branch relaxation, and generic LLVM branch/PEI passes.
- Risks:
  - `loadImmediate` uses `Align(2U)` for 32-bit constant-pool constants, which is notable for a 32-bit load path.
  - `insertIndirectBranch` relies on scratch-slot setup from frame lowering and can fatal if estimation was too small.
  - Branch analysis assumes recognizable terminators and can only handle certain branch shapes.
- Study notes: pair with `XtensaInstrInfo.td` to map opcode semantics to helper logic; `insertIndirectBranch` is especially important for large functions/relaxation.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaInstrInfo.h`
- Declares the Xtensa `TargetInstrInfo` subclass plus target-specific helpers for stack adjustment, immediate materialization, and branch manipulation.
- Key API: `adjustStackPtr`, `loadImmediate`, `getLoadStoreOpcodes`, stack-slot recognizers, branch analysis/insert/remove/reverse, and indirect-branch insertion.
- Dependencies: owns `XtensaRegisterInfo`, references `XtensaSubtarget`, includes generated instruction descriptors.
- Integration role: shared utility surface for frame lowering, register info, and later CFG/relaxation passes.
- Study note: this header is the best quick map of which non-pattern backend services Xtensa implements manually.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaInstrInfo.td`
- Main instruction-set specification in TableGen: ALU, shifts, loads/stores, branches, calls/returns, windowed ABI ops, boolean/fp/atomic/debug/exception/interrupt instructions, pseudos, and DSP include.
- Important symbols/config:
  - Core memory/control ops: `L32R`, `L8UI/L16SI/L16UI/L32I`, `S8I/S16I/S32I`, `J/JX`, `CALL0/CALLX0`, `RET`, `BR_JT`.
  - ABI/windowed ops: `ENTRY`, `CALL4/8/12`, `CALLX4/8/12`, `MOVSP`, `RETW`, `MOVSP_P`.
  - Custom-inserter pseudos: `SELECT`, `BRCC_FP`, `ATOMIC_CMP_SWAP_32_P`, load/store ops marked `usesCustomInserter = 1` for `MEMW`.
  - Feature gating is pervasive via `Requires<[...]>`.
- Dependencies: includes formats, operands, operators, and DSP definitions; uses many custom SD nodes from `XtensaOperators.td`.
- Integration role: source of generated opcode enums, matcher patterns, encoding/asm strings, and pseudo-op contracts used by lowering/custom inserters.
- Risks:
  - Many instructions rely on custom inserters or special lowering rather than direct patterns.
  - `BR_JT` is pseudo-only and later rewritten in asm printer.
  - Windowed and density variants coexist; selecting the wrong one is feature-sensitive.
- Study notes: use alongside `XtensaOperands.td` and `XtensaFeatures.td`; read the pseudo definitions because much backend behavior hangs off them, not just real opcodes.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaMachineFunctionInfo.h`
- Purpose: per-`MachineFunction` storage for Xtensa backend state not represented generically.
- Important fields: `BranchRelaxationScratchFrameIndex`, varargs metadata (`VarArgsFirstGPR`, `VarArgsOnStackFrameIndex`, `VarArgsInRegsFrameIndex`), `SaveFrameRegister`, and monotonically increasing `CPLabelId`.
- Dependencies: `MachineFunctionInfo`, `MachineFrameInfo`, target machine headers.
- Integration role: shared scratchpad used by lowering, frame lowering, and branch relaxation/constant-pool generation.
- Risks: no `.cpp` logic, so invariants are implicit; incorrect initialization/order of setters can corrupt varargs handling or branch relaxation.
- Study notes: `createCPLabelId()` is the source of per-function constant-pool label IDs referenced throughout lowering and asm printing.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaOperands.td`
- Defines immediate, memory, and symbolic operand classes plus parsers/encoders/decoders.
- Important symbols:
  - Immediate classes like `imm8`, `imm12`, `imm12m`, `uimm4`, `uimm5`, `shimm1_31`, `entry_imm12`, branch-specific `b4const`/`b4constu`.
  - Memory operands `mem8`, `mem16`, `mem32`, `mem32n` with `MIOperandInfo = (ops AR, offset)`.
  - Address patterns `addr_ish1/2/4` mapping to selector helpers.
  - Symbolic operands `pcrel32call`, `brtarget`, `jumptarget`, `ltarget`, `L32Rtarget`.
- Dependencies: encoder/decoder/parser/print methods are implemented elsewhere in MC/asm parser code; address complex patterns depend on `XtensaISelDAGToDAG`.
- Integration role: operand contract layer joining TableGen instruction definitions to parser, disassembler, and isel address matching.
- Risks: predicate tables for `b4const`/`b4constu` are bespoke and easy to get wrong; memory offsets are constrained by access width/alignment and directly shape legal addressing.
- Study notes: when an instruction encoding seems odd, inspect the operand’s encoder/decoder and immediate predicate here first.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaOperators.td`
- Declares Xtensa-specific SDNode type profiles and custom DAG operators.
- Important symbols: `Xtensa_call`, `Xtensa_callw8`, `Xtensa_ret`, `Xtensa_retw`, `Xtensa_pcrel_wrapper`, `Xtensa_brjt`, `Xtensa_select_cc`, `Xtensa_srcl`, `Xtensa_srcr`, `Xtensa_movsp`, `Xtensa_rur`, FP compare nodes, `Xtensa_select_cc_fp`, `Xtensa_madd/msub/movs`.
- Dependencies: consumed by lowering code and instruction patterns in `XtensaInstrInfo.td`.
- Integration role: semantic glue between LLVM ISD and Xtensa-specific pseudos/real ops.
- Risks: type profiles enforce assumptions like pointer-typed call operands and `i32` control immediates; mismatches show up as selection/legalization issues rather than local compile errors.
- Study notes: cross-reference every custom op here with its lowering site in `XtensaISelLowering.cpp` and its pattern/pseudo in `XtensaInstrInfo.td`.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaProcessors.td`
- Declares named processors and their enabled feature sets.
- Important definitions: `Proc`, `generic`, `esp32`, `esp8266`. `esp32` enables dense/windowed/fp/mac16/atomics/TLS/div/debug/etc.; `esp8266` is a smaller subset with `extendedl32r` and without windowed/fp.
- Dependencies: feature atoms from `XtensaFeatures.td`.
- Integration role: user-facing CPU names map to concrete backend capability bundles and therefore ABI/instruction legality.
- Risks: processor feature lists define real compatibility boundaries; e.g. `esp32` enables `FeatureTHREADPTR` and `FeatureS32C1I`, which materially changes TLS/atomic lowering.
- Study notes: useful starting point when reproducing target-specific behavior, because many code paths are feature-gated rather than CPU-name-gated.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaRegisterInfo.cpp`
- Implements callee-saved/preserved masks, reserved regs, frame-index elimination, and frame-register selection.
- Important symbols: `getCalleeSavedRegs`, `getCallPreservedMask`, `getReservedRegs`, `eliminateFrameIndex`, `getFrameRegister`.
- Dependencies: generated register info, `XtensaInstrInfo`, `XtensaSubtarget`, machine frame info.
- Integration role: translates abstract frame indices into concrete `[frame/base reg + imm]` forms and selects ABI-specific FP registers (`A15` non-windowed, `A7` windowed).
- Risks:
  - Frame-index elimination always computes `Offset = SPOffset + StackSize + imm`, then may synthesize an address computation if it does not fit the opcode.
  - Choice of `SP` vs frame register for object classes is heuristic over callee-saved FI range; bugs here would misaddress locals/args.
  - Comment typo for `THREADPTR` says “Reserve frame pointer”.
- Study notes: read with `emitPrologue`/`emitEpilogue`; the frame register chosen here explains why windowed ABI prologue saves/restores FP-related state specially.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaRegisterInfo.h`
- Declares the Xtensa register-info subclass and target requirements around scavenging/liveness.
- Important API: requires register and frame-index scavenging, tracks liveness after RA, exposes callee-saved/preserved masks, reserved regs, frame-index elimination, and frame-register query.
- Dependencies: includes generated register descriptors and target opcode namespace.
- Integration role: backend contract for register allocation, PEI, and frame reference rewriting.
- Study note: the forced `requiresRegisterScavenging`/`requiresFrameIndexScavenging` flags foreshadow the large-offset and branch-relaxation scratch-slot logic elsewhere.
