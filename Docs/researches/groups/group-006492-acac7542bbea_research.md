## `sources/llvm-project/llvm/lib/Target/AVR/AVRISelLowering.cpp`
- Purpose: core AVR `TargetLowering` implementation for SelectionDAG legalization, custom lowering, calling convention assignment, pseudo expansion via custom inserters, and inline asm constraint handling.
- Important symbols/configuration: `AVRTargetLowering` constructor marks many ops as `Custom` or `Expand`, especially shifts, comparisons, `BR_CC`/`SETCC`/`SELECT_CC`, `VASTART`, `INLINEASM`, div/rem, atomics, varargs, and address nodes. It also sets AVR register classes, boolean representation, stack pointer save/restore register, alignment, and disables jump tables by setting minimum entries to `UINT_MAX`.
- Key lowering logic: `LowerShifts` is the densest path, with special handling for constant/non-constant 8/16/32-bit shifts and rotate optimizations using AVR-specific DAG nodes like `SWAP`, `LSLBN`, `ASRWN`, `LSLW`. `getAVRCmp` rewrites compares to exploit AVR flags, constant folding, and `TST`-based sign checks. `LowerDivRem` routes signed/unsigned div/rem pairs to runtime libcalls returning `{quot, rem}` structs.
- Calling convention integration: `analyzeArguments` and `analyzeReturnValues` encode AVR ABI register packing rules, including “all-or-stack” argument placement for aggregates, tiny-core register subsets, and even-byte rounding. `LowerFormalArguments`, `LowerCall`, `LowerCallResult`, and `LowerReturn` wire that ABI into DAG call/return nodes.
- Machine-level integration role: `EmitInstrWithCustomInserter` expands pseudo shifts, selects, mul cleanup, zero-register copies, and atomic RMW sequences into explicit CFG/instruction sequences. This bridges TableGen pseudos from `AVRInstrInfo.td` into real machine code.
- Dependencies: heavily depends on `AVRSubtarget` for feature gating and special registers, `AVRMachineFunctionInfo` for varargs/interrupt metadata, `AVRInstrInfo`/TableGen-generated opcodes via `AVR` namespace, and `AVRISD` custom DAG nodes declared elsewhere.
- Risks: this file encodes many AVR-specific correctness assumptions in ad hoc rewrites. Fragile areas include shift amount corner cases, compare rewrites around overflow/wrap, stack argument store ordering, program-memory indexed addressing restrictions, and preserving the architectural zero register around inline asm, interrupts, and multiplication.
- Study notes: read in three passes: constructor legality table, compare/shift lowering, then ABI/custom inserter sections. Most backend behavior is explained by matching `AVRISD::*` nodes here to patterns/pseudos in `AVRInstrInfo.td`.

## `sources/llvm-project/llvm/lib/Target/AVR/AVRISelLowering.h`
- Purpose: declaration surface for AVR DAG lowering and backend-specific lowering hooks.
- Important symbols: `AVRTargetLowering` overrides core LLVM hooks for operation lowering, illegal type replacement, addressing modes, calling convention lowering, custom inserters, inline asm constraints, and named-register lookup.
- Configuration choices exposed here: shift amounts are always `i8`, compare libcalls return `i8`, arguments are not split little-endian, and `preferredShiftLegalizationStrategy` forces wider shifts toward libcalls unless custom lowering intervenes.
- Integration role: this header is the contract between generic SelectionDAG infrastructure and AVR-specific lowering in `AVRISelLowering.cpp`; it also exposes helper entry points such as `insertShift`, `insertWideShift`, and `insertAtomicArithmeticOp` used during pseudo expansion.
- Dependencies: inherits from `TargetLowering`, stores a reference to `AVRSubtarget`, and relies on generated `AVRISD` node enums via other included headers.
- Risks/study notes: the header is compact, but it reveals backend policy decisions that matter later: custom compare lowering, custom shifts, no tail calls, and explicit inline asm/register-name support. Use it as a map before reading the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/AVR/AVRInstrFormats.td`
- Purpose: reusable TableGen instruction encoding format library for AVR 16-bit/32-bit instructions and pseudos.
- Important symbols/configuration: `AVRInst`, `AVRInst16`, `AVRInst32`, and many encoding templates such as `FRdRr`, `FRdK`, `FSTLD`, `FSTDLDD`, `FBRk`, `F32BRk`, `F32DM`. Pseudo base classes like `Pseudo`, `SelectPseudo`, `ShiftPseudo`, `StorePseudo`, `ExtensionPseudo` attach backend behavior flags like `usesCustomInserter`, `Defs`, `Uses`, and `hasSideEffects`.
- Integration role: these classes are the encoding and semantic scaffolding used by `AVRInstrInfo.td`; generated instruction descriptors from these definitions drive `AVRInstrInfo`, lowering patterns, disassembly, and assembler emission.
- Dependencies: TableGen `Instruction` base class plus generated encoder/decoder support. Some formats declare `DecoderMethod`/`PostEncoderMethod`, so assembler/disassembler code elsewhere must implement those hooks.
- Risks: many AVR encodings are irregular, and this file encodes those irregularities in bitfield templates. Formats with manual encoder/decoder hooks (`FSTLD`, `memri`-related users) are especially sensitive to operand ordering and bit placement.
- Study notes: understand this file before reading `AVRInstrInfo.td`; it explains why many AVR instructions are defined as aliases or pseudos instead of direct one-to-one encodings.

## `sources/llvm-project/llvm/lib/Target/AVR/AVRInstrInfo.cpp`
- Purpose: AVR `TargetInstrInfo` implementation for register copies, stack slot loads/stores, branch analysis/insertion/removal, instruction sizing, and branch relaxation support.
- Important symbols: `copyPhysReg`, `storeRegToStackSlot`, `loadRegFromStackSlot`, `analyzeBranch`, `insertBranch`, `removeBranch`, `reverseBranchCondition`, `getInstSizeInBytes`, `insertIndirectBranch`, plus condition helpers `getBrCond`, `getCondFromBranchOpc`, `getOppositeCondition`.
- Integration role: this is the post-isel machine instruction policy layer. It decides how virtual/machine-level operations become concrete instruction sequences, especially around branches and frame slot traffic. `AVRTargetLowering` custom inserters rely on descriptors/policies exposed here.
- Dependencies: uses `AVRMachineFunctionInfo` to mark spills, `AVRRegisterInfo` for register splitting/legality, `AVRSubtarget` features like `hasMOVW()` and `hasJMPCALL()`, and generated opcode metadata from `AVRGenInstrInfo.inc`.
- Risks: branch analysis is intentionally conservative and only handles a subset of branch patterns. The `LDDWRdYQ` workaround for PR13375 indicates known register allocator/early-clobber fragility. `insertIndirectBranch` is misnamed and may still emit `RJMP` even when out of range if hardware lacks `JMP`, deferring failure to the linker.
- Study notes: read `copyPhysReg` and branch functions first; they show practical AVR constraints like paired-register copies, fallthrough branch rewrites, and fixed-size instruction accounting.

## `sources/llvm-project/llvm/lib/Target/AVR/AVRInstrInfo.h`
- Purpose: public interface for AVR instruction information and AVR-specific condition/operand flag enums.
- Important symbols: `AVRCC::CondCodes` defines backend condition code ABI shared with lowering and TableGen patterns; `AVRII::TOF` defines symbol target flags for low/high/negated reloc fragments. `AVRInstrInfo` exposes branch helpers and core `TargetInstrInfo` overrides.
- Integration role: consumed by lowering (`AVRISelLowering.cpp`), MC lowering (`AVRMCInstLower.cpp`), register info, and any code needing AVR branch condition translation.
- Dependencies: includes `AVRRegisterInfo.h` and generated `AVRGenInstrInfo.inc`.
- Risks/study notes: `AVRCC::CondCodes` must stay synchronized with `AVRInstrInfo.td` condition leaf values; `AVRII::TOF` must stay aligned with `AVRMCInstLower` relocation lowering logic.

## `sources/llvm-project/llvm/lib/Target/AVR/AVRInstrInfo.td`
- Purpose: main AVR instruction set description, including custom SDNodes, operands, predicates, instruction defs, pseudos, aliases, and ISel patterns.
- Important symbols/configuration: defines AVR-specific DAG nodes (`AVRcall`, `AVRcmp`, `AVRbrcond`, shift nodes, `AVRselectcc`, `AVRWrapper`), operand encodings (`memri`, `call_target`, `imm_ldi8`, `relbrtarget_7`), subtarget predicates (`HasJMPCALL`, `SupportsMultiplication`, `HasTinyEncoding`, etc.), and the actual instruction/pseudo inventory.
- Integration role: this is the hub tying frontend DAG nodes from `AVRISelLowering` to machine instructions. Pseudos such as `Select8/16`, `Lsl8/16/32`, `AtomicLoadAdd*`, `CopyZero`, `FRMIDX`, `STDSPQRr`, and many wide ops are later expanded by custom inserters or pseudo-expansion passes.
- Dependencies: builds on `AVRInstrFormats.td`; generated outputs feed `AVRInstrInfo`, `AVRRegisterInfo`, `AVRSelectionDAGInfo`, encoder/decoder tables, and MC layer behavior.
- Risks: many instructions are described as pseudos with semantic patterns that assume later expansion is correct. Backend correctness depends on agreement between these patterns, `AVRISelLowering.cpp`, and pseudo expanders. Comments point to known compromises, e.g. `anyext` using `ZEXT` due to issue `#132203`, and frame-index/store pseudos working around allocator behavior.
- Study notes: treat this as the semantic catalog. Follow a single feature end-to-end: e.g. `AVRlslLoop` DAG node -> `Lsl16` pseudo -> `EmitInstrWithCustomInserter` expansion.

## `sources/llvm-project/llvm/lib/Target/AVR/AVRMCInstLower.cpp`
- Purpose: lowers `MachineInstr`/`MachineOperand` into `MCInst`/`MCOperand` for asm/object emission.
- Important symbols: `lowerInstruction` handles operand-type translation and skips implicit registers/register masks; `lowerSymbolOperand` interprets `AVRII::MO_LO`, `MO_HI`, `MO_NEG` and wraps symbols in AVR-specific `AVRMCExpr` relocation modifiers, with special handling for function symbols in program memory (`PM_LO8`, `PM_HI8`, or `*_GS` for extended-call devices).
- Integration role: final bridge from machine backend to MC layer; it preserves target flags that were attached earlier in instruction selection/asm printing paths.
- Dependencies: `AVRInstrInfo.h` for `AVRII::TOF`, `AVRSubtarget` for `hasEIJMPCALL()`, `AVRMCAsmInfo.h`/`AVRMCExpr`, `AsmPrinter`, and symbol mangling support.
- Risks: relocation correctness depends on consistent use of target flags upstream. Function-vs-data symbol distinction changes relocation kind, so misclassified operands could break code generation for flash/program-memory accesses.
- Study notes: small file, but essential for understanding how low/high-byte relocations for AVR addresses actually reach emitted assembly/object code.

## `sources/llvm-project/llvm/lib/Target/AVR/AVRMCInstLower.h`
- Purpose: declaration for the MC lowering helper class.
- Important symbols: `AVRMCInstLower`, `lowerInstruction`, and `lowerSymbolOperand`; stores `MCContext` and `AsmPrinter` references.
- Integration role: used by the AVR asm printer path to convert machine instructions into MC form just before printing/encoding.
- Dependencies: includes `AVRSubtarget.h` because symbol lowering needs subtarget feature inspection.
- Study notes: this header is mostly a thin interface; the interesting policy is entirely in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/AVR/AVRMachineFunctionInfo.h`
- Purpose: AVR-specific per-`MachineFunction` state container.
- Important symbols: booleans for `HasSpills`, `HasAllocas`, `HasStackArgs`, interrupt/signal handler classification, `CalleeSavedFrameSize`, and `VarArgsFrameIndex`. Constructor derives ISR/signal status from calling convention or function attributes.
- Integration role: consulted by register info (`getCalleeSavedRegs`), lowering (`LowerVASTART`, varargs setup, returns), and likely frame lowering/prolog-epilog code outside this subset.
- Dependencies: `MachineFunctionInfo`, `Function`, `CallingConv`.
- Risks: several fields are pure backend bookkeeping and must be updated consistently by other passes; stale values could affect save-list choice or frame layout. `VarArgsFrameIndex` defaulting to `0` is harmless only if set before use.
- Study notes: short but important; it explains how interrupt handling influences register save policy and return opcode choice elsewhere.

## `sources/llvm-project/llvm/lib/Target/AVR/AVRRegisterInfo.cpp`
- Purpose: AVR `TargetRegisterInfo` implementation for callee-saved sets, reserved regs, frame-index elimination, frame register selection, pointer register policy, register splitting, and coalescing constraints.
- Important symbols: `getCalleeSavedRegs`, `getCallPreservedMask`, `getReservedRegs`, `eliminateFrameIndex`, `getFrameRegister`, `getPointerRegClass`, `splitReg`, `shouldCoalesce`.
- Frame handling details: `eliminateFrameIndex` rewrites `FRMIDX` pseudos into frame-pointer copies plus `ADIW`/`SUBIW`-style adjustments, folds adjacent offset instructions, and materializes large frame offsets by temporarily adjusting/restoring `Y` and preserving `SREG`. Normal frame-index operands are rewritten to `R29R28 + imm6`.
- Integration role: central for register allocation and PEI interaction. It enforces AVR architectural reservations (`R0`, `R1`, `SP`, always `Y`; more on tiny cores), constrains pointer-class usage, and mediates stack slot accesses emitted by `AVRInstrInfo`.
- Dependencies: `AVRMachineFunctionInfo`, `AVRSubtarget`, `AVRInstrInfo`, frame lowering, generated register tables.
- Risks: the large-offset frame-index rewrite is invasive and flag-sensitive; comments explicitly mention the need to save/restore `SREG` to avoid breaking compare+branch sequences. Always reserving `Y` is pragmatic but may cost registers. Tiny-core reservations drastically shrink allocatable state.
- Study notes: focus on `eliminateFrameIndex`; it explains many stack-frame constraints and why some pseudos exist in `AVRInstrInfo.td`.

## `sources/llvm-project/llvm/lib/Target/AVR/AVRRegisterInfo.h`
- Purpose: declaration for AVR register-info policies.
- Important symbols: exposes the main overrides plus `splitReg` helper for decomposing 16-bit `DREGS` into lo/hi 8-bit registers.
- Integration role: shared by instruction info, lowering, and allocator/frame code; provides the target register policy surface used throughout this backend slice.
- Dependencies: generated `AVRGenRegisterInfo.inc`.
- Study notes: use this as an index for where to look in the `.cpp`; the backend-specific behavior is almost entirely implementation-side.

## `sources/llvm-project/llvm/lib/Target/AVR/AVRRegisterInfo.td`
- Purpose: TableGen definition of AVR registers, subregisters, alt names, register pairs, register classes, and status register class.
- Important symbols/configuration: single-byte regs `R0`..`R31`, `SPL/SPH`, paired regs like `R31R30`/`R29R28`/`R27R26`, pseudo unaligned pairs like `R26R25`, subregs `sub_lo`/`sub_hi`, alt-name index `ptr`, and many register classes (`GPR8`, `LD8`, `DREGS`, `PTRREGS`, `PTRDISPREGS`, `DREGSNOZ`, `GPRSP`, `CCR`).
- Integration role: generated tables from here define legal allocation spaces, subregister relationships, inline asm register-class matching, pointer register naming, and dwarf numbering used throughout the backend.
- Dependencies: feeds generated register-info code included by `AVRRegisterInfo.h/.cpp` and referenced by instruction definitions in `AVRInstrInfo.td`.
- Risks: class membership is policy-heavy. Excluding `Z` from `GPR8NOZ`/`DREGSNOZ` is a correctness workaround for stack-frame pseudos; changing register-class contents can silently affect allocation, inline asm, and pseudo expansion legality.
- Study notes: `DREGS` includes both aligned and pseudo unaligned pairs; that is a major AVR backend trick that explains many wide-op and ABI allocation paths.

## `sources/llvm-project/llvm/lib/Target/AVR/AVRSelectionDAGInfo.cpp`
- Purpose: constructs AVR’s generated SelectionDAG node info table wrapper.
- Important symbols: `AVRSelectionDAGInfo::AVRSelectionDAGInfo()` passes `AVRGenSDNodeInfo` into `SelectionDAGGenTargetInfo`; destructor is defaulted.
- Integration role: lightweight glue letting generated AVR SDNode metadata participate in SelectionDAG infrastructure.
- Dependencies: generated `AVRGenSDNodeInfo.inc`.
- Study notes: no target-specific policy here; it exists so custom SDNodes declared in `.td` files have runtime metadata.

## `sources/llvm-project/llvm/lib/Target/AVR/AVRSelectionDAGInfo.h`
- Purpose: declaration for AVR’s `SelectionDAGTargetInfo` subclass.
- Important symbols: includes generated SDNode enums via `GET_SDNODE_ENUM`, exposing AVR-specific DAG node IDs used by lowering/patterns.
- Integration role: type hook used by `AVRSubtarget` to publish DAG info to the rest of LLVM.
- Dependencies: `SelectionDAGTargetInfo.h`, generated `AVRGenSDNodeInfo.inc`.
- Study notes: useful mainly to locate the generated enum namespace backing `AVRISD::*`.

## `sources/llvm-project/llvm/lib/Target/AVR/AVRShiftExpand.cpp`
- Purpose: IR-level function pass that expands non-constant, non-8/16-bit shifts into explicit loops before type legalization.
- Important symbols: `AVRShiftExpand` pass, `runOnFunction`, and `expand(BinaryOperator*)`. It only rewrites `shl`, `lshr`, `ashr` when the shift amount is variable and the value type is wider than 16 bits.
- Integration role: prevents generic legalization from lowering wide variable shifts into nonexistent AVR libcalls like `__ashlsi3`. This pass complements the SelectionDAG-level constant-shift handling in `AVRISelLowering.cpp`.
- Dependencies: LLVM IR builders and pass registration; declared externally through `createAVRShiftExpandPass()` in `AVR.h` or related infrastructure.
- Risks: it rewrites CFG and inserts PHIs manually, so dominance/branch structure correctness matters. It truncates shift counts to `i8`, which matches AVR lowering expectations but is a target-specific semantic choice.
- Study notes: read this before `LowerShifts` for the full shift story: variable wide shifts are handled in IR, while constant wide shifts are custom-lowered later.

## `sources/llvm-project/llvm/lib/Target/AVR/AVRSubtarget.cpp`
- Purpose: AVR subtarget construction and feature parsing.
- Important symbols: `AVRSubtarget` constructor initializes generated subtarget info, `InstrInfo`, and `TLInfo`, then parses features; `initializeSubtargetDependencies` reruns feature parsing and returns `*this`.
- Integration role: creates the per-CPU/per-feature backend configuration object used by instruction info, lowering, frame lowering, and MC codegen.
- Dependencies: generated `AVRGenSubtargetInfo.inc`, `AVRTargetMachine`, `AVR.h`.
- Risks: feature parsing happens in both the constructor initializer path and again in the body/initializer helper, so the ordering must remain valid for objects that depend on subtarget flags during construction.
- Study notes: very small file; the real subtarget surface is in the header and generated feature tables.

## `sources/llvm-project/llvm/lib/Target/AVR/AVRSubtarget.h`
- Purpose: declares the AVR subtarget object and publishes subtarget-specific services and feature queries.
- Important symbols/configuration: getters for `InstrInfo`, `FrameLowering`, `TargetLowering`, `SelectionDAGInfo`, and `RegisterInfo`; generated feature accessors; hardware-specific helpers like `getIORegisterOffset`, `getELFArch`, `getIOReg*`, `getTmpRegister`, `getZeroRegister`, and `enableSubRegLiveness() = true`.
- Integration role: this is the central capability/configuration object referenced throughout the backend subset. Many decisions in lowering and instruction selection branch on `hasTinyEncoding()`, `hasADDSUBIW()`, `supportsMultiplication()`, `hasEIJMPCALL()`, and similar getters declared here.
- Dependencies: aggregates `AVRInstrInfo`, `AVRFrameLowering`, `AVRTargetLowering`, and `AVRSelectionDAGInfo`; includes generated `AVRGenSubtargetInfo.inc`.
- Risks: tmp/zero register mapping differs between normal AVR and AVRTiny (`R0/R1` vs `R16/R17`), so any code assuming fixed architectural registers must go through these helpers. The IO register offset and `SPH` availability are also feature-dependent.
- Study notes: use this header as the backend capability map; nearly every target-specific conditional seen elsewhere comes from getters defined/generated here.
