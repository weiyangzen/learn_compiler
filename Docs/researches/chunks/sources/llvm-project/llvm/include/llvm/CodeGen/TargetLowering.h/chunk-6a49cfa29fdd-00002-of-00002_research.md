## `sources/llvm-project/llvm/include/llvm/CodeGen/TargetLowering.h`

This chunk is the tail of LLVM CodeGen’s `TargetLowering` interface. It exposes target customization hooks and SelectionDAG helper routines used during instruction selection, DAG legalization/combining, and late machine-instruction emission.

Important visible symbols include `LegalizeSetCCCondCode`, which legalizes `SETCC` / `VP_SETCC` condition codes and reports whether the caller must invert the result; custom instruction hooks `EmitInstrWithCustomInserter` and `AdjustInstrPostInstrSelection`; stack protector hooks `useLoadStackGuardNode` and `emitStackGuardXorFP`; TLS and jump-table lowering helpers; and several DAG transform helpers such as `lowerCmpEqZeroToCtlzSrl`, `expandVectorNaryOpBySplitting`, and `scalarizeExtractedVectorLoad`.

The private methods are mostly compare/div-rem optimization helpers: folding `setcc` with `and` / `or` / binary ops, optimizing signed truncation checks, hoisting masks around logical shifts, folding signed and unsigned remainder equality checks, and expanding unsigned div/rem by constants through decomposition or multiply-high magic.

Dependencies visible in the signatures include core LLVM CodeGen and SelectionDAG types: `SelectionDAG`, `SDValue`, `SDNode`, `EVT`, `SDLoc`, `MachineInstr`, `MachineBasicBlock`, `MachineFunction`, `LoadSDNode`, `DAGCombinerInfo`, `CallingConv::ID`, `Type`, `AttributeList`, `DataLayout`, `APInt`, and `SmallVectorImpl`. The final free function `GetReturnInfo` computes lowered return-value `EVT`s and `ISD::OutputArg` flags for a calling convention and return type.

Integration-wise, this header defines extension points that target backends override to customize lowering behavior without changing the generic SelectionDAG pipeline. The hooks bridge target-independent LLVM IR lowering, target-specific legalization, DAG combines, machine instruction insertion, TLS lowering, stack protector lowering, and ABI return lowering.

Risks are mostly semantic-contract risks. `LegalizeSetCCCondCode` requires callers to honor `NeedInvert`; missing that inversion would silently reverse compare results. `EmitInstrWithCustomInserter` can create or modify machine basic blocks, so backend implementations must preserve control-flow correctness. `emitStackGuardXorFP` defaults to `llvm_unreachable`, making it unsafe to call unless the target implements the matching stack-guard behavior. Private DAG folds are likely sensitive to poison/undef, signedness, vector legality, and constant-width edge cases.

Study notes: this chunk is useful for understanding where LLVM target backends plug into SelectionDAG lowering. Focus on the override hooks first, then the helper methods that expose target preferences or canonical lowering patterns. The ABI-facing `GetReturnInfo` declaration marks a boundary between IR type/attribute analysis and backend calling-convention lowering.
