## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/FastISel.cpp`
Purpose: target-independent core of `FastISel`, LLVM’s fast but intentionally limited IR-to-MachineInstr path for `-O0`. It emits simple instructions directly, falls back cleanly to SelectionDAG when types/ops/calling-convention details exceed its coverage, and does some cheap compile-time-friendly canonicalization.

Important symbols/configuration:
- `startNewBlock`, `finishBasicBlock`, `flushLocalValueMap`, `recomputeInsertPt`, `removeDeadCode`, `removeDeadLocalValueCode`: manage the “local value area” where transient materializations are inserted, then prune dead vregs if fast isel later bails out.
- `getRegForValue`, `materializeRegForValue`, `materializeConstant`, `lookUpRegForValue`, `updateValueMap`: central SSA/value-to-vreg mapping logic, split between cross-block `FuncInfo.ValueMap` and block-local `LocalValueMap`.
- `selectInstruction` is the main dispatcher. It tries target-independent selection via `selectOperator`, then target hooks via `fastSelectInstruction`, and rewinds emitted code on failure.
- `selectBinaryOp`, `selectGetElementPtr`, `selectCall`, `selectIntrinsicCall`, `selectCast`, `selectBitCast`, `selectFreeze`, `selectFNeg`, `selectExtractValue`: visible generic selectors.
- Call/intrinsic lowering helpers: `lowerCallTo`, `lowerCallOperands`, `selectStackmap`, `selectPatchpoint`, `selectXRayCustomEvent`, `selectXRayTypedEvent`.
- Extensible target hooks default to failure: `fastLowerArguments`, `fastLowerCall`, `fastLowerIntrinsicCall`, `fastEmit_*`.
- Statistics: `NumFastIselSuccessIndependent`, `NumFastIselSuccessTarget`, `NumFastIselDead`.

Dependencies:
- Deeply tied to `FunctionLoweringInfo`, `MachineFunction`/`MachineBasicBlock`/`MachineInstr`, `MachineRegisterInfo`, `TargetInstrInfo`, `TargetLowering`, `TargetRegisterInfo`, `DataLayout`, and LLVM IR classes.
- Uses `StackMaps`/`PatchPointOpers` ABI metadata, debug metadata lowering, and branch probability info.
- Relies on target backends to implement actual machine opcode selection through `fastEmit_*`, `fastLower*`, and `fastSelectInstruction`.

Integration role:
- Sits between IR and machine IR for the fast-selection path; cooperates with `FunctionLoweringInfo` state and must leave machine CFG/debug/PHI state consistent even on partial failure.
- Shares conventions with SelectionDAG lowering so fallback can re-handle unsupported instructions without semantic loss.
- Handles special ABI-sensitive pseudo ops (`STACKMAP`, `PATCHPOINT`, XRay patchable calls) directly when practical.

Risks:
- Coverage is intentionally partial: illegal/non-simple types, vector GEPs, dynamic allocas, many operand bundles, constrained inline asm, and some calling-convention cases force fallback.
- Correctness depends on careful rollback of dead local code and PHI updates; stale local materializations or reg fixups would be subtle backend bugs.
- Some transforms are intentionally cheap and local (`sdiv exact` by power-of-two to shift, `urem pow2` to `and`); target legality or edge-case mismatches would be easy places to study.
- Debug lowering has multiple modes (`DBG_VALUE` vs `DBG_INSTR_REF`) and explicitly drops info in unsupported situations.

Study notes:
- Read `selectInstruction` first, then `getRegForValue`/`materialize*` to understand value lifetime and fallback behavior.
- `fastEmit_ri_` is a key helper: it tries immediate forms first, then materializes constants and retries as register-register.
- PHI handling is deferred through `FuncInfo.PHINodesToUpdate`; local value cleanup must account for those pseudo-uses.
- The file mixes target-independent policy with target hook boundaries; that split defines what each backend must provide for FastISel support.

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/FunctionLoweringInfo.cpp`
Purpose: initializes and owns per-function lowering state shared by SelectionDAG and FastISel, especially IR-value-to-vreg mapping, stack object setup, EH block metadata, PHI placeholders, and lightweight value facts.

Important symbols/configuration:
- `FunctionLoweringInfo::set(...)` is the main initializer. It computes `CanLowerReturn`, scans the IR for allocas/calls/intrinsics, creates `MachineBasicBlock`s, allocates PHI result vregs, and maps EH metadata to machine blocks.
- `isUsedOutsideOfDefiningBlock`: decides which instruction results must be exported into `ValueMap`.
- `getPreferredExtendForValue`: heuristic for signed vs unsigned extension preference based on compare/call users; skipped at `-O0`.
- `StaticAllocaMap`: records static allocas folded into the frame layout.
- `InitializeRegForValue`, `CreateReg`, `CreateRegs`: allocate vregs, including multi-register aggregates/expanded values.
- `ComputePHILiveOutRegInfo`, `GetLiveOutRegInfo`: maintain conservative known-bits / sign-bit information for PHI destinations.
- EH helpers include `CatchObjects`, funclet personality handling, and `getCatchPadExceptionPointerVReg`.
- `clear()` resets all function-specific maps, including reg fixups and statepoint bookkeeping.

Dependencies:
- Depends on `SelectionDAG`, `TargetLowering`, `MachineFunction`, `MachineFrameInfo`, `MachineRegisterInfo`, EH helpers (`WinEHFuncInfo`), `UniformityAnalysis`, and IR constructs like `AllocaInst`, `PHINode`, `IntrinsicInst`, `CallBase`.
- Uses target frame lowering for stack alignment/realignment and target lowering for return legality, varargs, inline asm constraints, and register classes.

Integration role:
- Provides the shared contract that FastISel and SelectionDAG rely on: `ValueMap`, `MBBMap`, static frame indices, PHI placeholders, return-lowering legality, and machine-level metadata flags.
- Pre-creates machine PHIs so later lowering only has to fill incoming operands.
- Captures function-wide properties that alter later codegen, such as `setHasVAStart`, `setHasFakeUses`, `setExposesReturnsTwice`, `setHasMustTailInVarArgFunc`, and opaque SP adjustments.

Risks:
- Static-vs-dynamic alloca decisions are target- and alignment-sensitive; mistakes affect frame layout and catch-object placement.
- `InitializeRegForValue` asserts `VirtReg2Value.empty()`, so reverse mapping is expected to be built lazily after normal initialization, not incrementally.
- `ComputePHILiveOutRegInfo` is conservative and explicitly weak on big-endian multi-register integers.
- EH pad filtering is delicate: some IR EH blocks are “imaginary” and must not get normal machine blocks/instructions.

Study notes:
- Start with `set()`; it explains most persistent lowering state in one pass.
- The distinction between `StaticAllocaMap` and variable-sized objects is central to later addressing/debug behavior.
- `ValueMap` is allocated only for values escaping their block; block-local FastISel caching is separate.
- The preferred-extend heuristic is a useful example of cross-user analysis performed before actual instruction selection.

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/InstrEmitter.cpp`
Purpose: converts selected `SelectionDAG` nodes into concrete `MachineInstr`s, allocating virtual registers, constraining register classes, preserving machine/IR flags, and emitting debug/value-tracking instructions.

Important symbols/configuration:
- `CountResults` and `countOperands` define how SDNode results/operands map onto machine defs/uses, excluding chain/glue and handling physreg/register-mask implicit uses.
- `EmitMachineNode` is the main path for target-selected nodes; `EmitSpecialNode` handles target-independent leftovers like `CopyToReg`, `CopyFromReg`, labels, lifetime markers, pseudo probes, and inline asm.
- `EmitCopyFromReg`, `CreateVirtualRegisters`, `getVR`, `AddRegisterOperand`, `AddOperand`, `ConstrainForSubReg`: core register materialization and operand lowering machinery.
- Special subregister/value-composition handlers: `EmitSubregNode`, `EmitCopyToRegClassNode`, `EmitRegSequence`.
- Debug pipeline: `EmitDbgValue`, `EmitDbgInstrRef`, `EmitDbgNoLocation`, `EmitDbgValueList`, `EmitDbgValueFromSingleOp`, `EmitDbgLabel`, `AddDbgValueLocationOps`, `GetMOForConstDbgOp`.
- `MinRCSize = 4`: heuristic floor when trying to shrink a vreg into a tighter register class before falling back to emitting copies.

Dependencies:
- Depends on `SelectionDAGNodes`, `MachineInstrBuilder`, `MachineRegisterInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, `TargetLowering`, `MachineConstantPool`, stackmap metadata, and DWARF debug metadata.
- Uses `MachineSDNode` memoperands and post-isel target hooks (`AdjustInstrPostInstrSelection`).
- Inline asm emission relies on `InlineAsm::Flag` encoding embedded in DAG operands.

Integration role:
- This is the bridge from already-selected DAG patterns to actual machine IR inserted into a `MachineBasicBlock`.
- It maintains `VRBaseMap`, the transient mapping from `SDValue` to base vreg/physreg, enabling later operands and debug nodes to reference emitted defs.
- It also propagates semantic flags from `SDNodeFlags` to `MachineInstr` flags and handles target op peculiarities like `STACKMAP`, `PATCHPOINT`, `STATEPOINT`, and convergence control glue.

Risks:
- Register-class reconciliation is subtle; when constraints conflict, the emitter may constrain or copy, affecting coalescing quality and correctness.
- Physreg defs/uses are inferred from multiple sources: implicit defs, extra SDNode results, glued users, `RegisterSDNode` operands. Missing one can mis-mark liveness/deadness.
- Debug instruction references intentionally allow partially unresolved vreg references for later fixup; consumers must finalize them correctly.
- Inline asm handling is operand-encoding-heavy and manually ties operands / early-clobbers, so it is a common source of backend-sensitive bugs.

Study notes:
- `EmitMachineNode` is the best entry point; it shows the full emission lifecycle.
- `AddOperand` is the type-dispatch center for SD operands: constants, frame indices, globals, block addresses, masks, symbols, or vregs.
- The debug code distinguishes “location by value now” from “location by instruction reference patched later”; that split matters for modern LLVM debug pipelines.
- Subregister handling is optimized for copy/coalescing opportunities, not just naïve emission.

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/InstrEmitter.h`
Purpose: declaration surface for `InstrEmitter`, the SelectionDAG-to-MachineInstr emission helper.

Important symbols/configuration:
- `VRBaseMapType = SmallDenseMap<SDValue, Register, 16>`: per-emission mapping from DAG values to emitted registers.
- State members capture the current machine context: `MF`, `MRI`, `TII`, `TRI`, `TLI`, current `MBB`, insertion point, and `EmitDebugInstrRefs`.
- Public API is small and task-focused: `CountResults`, debug-emission methods, `EmitNode`, `getBlock`, `getInsertPos`, constructor.
- Private helpers expose the internal split between machine-node emission, special-node emission, operand emission, vreg allocation, and subregister handling.

Dependencies:
- Includes `DenseMap`, `MachineBasicBlock`, and `SelectionDAGNodes`; forward-declares `MachineInstrBuilder`, `MCInstrDesc`, debug node classes, `TargetLowering`, and `TargetMachine`.

Integration role:
- Provides the interface consumed by SelectionDAG isel/emission code while hiding the implementation details in `InstrEmitter.cpp`.
- The header makes clear that debug emission is a first-class part of instruction emission, not a separate late pass.

Risks:
- Interface is intentionally stateful around one block and insertion point; misuse across blocks or stale `VRBaseMap` would be easy to get wrong.
- Many helpers depend on matching invariants between SDNode shape and `MCInstrDesc`; those contracts are implicit here and enforced in `.cpp`.

Study notes:
- Read this header before `InstrEmitter.cpp` to understand the main abstraction boundaries.
- The most important design clue is that `EmitNode` dispatches only on `Node->isMachineOpcode()`: everything else is organized around that binary split.
