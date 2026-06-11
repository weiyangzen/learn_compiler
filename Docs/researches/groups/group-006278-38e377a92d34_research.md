## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CallLowering.cpp`
Purpose: shared GlobalISel call/return lowering support. This file translates IR call/return attributes and LLVM types into `CallLoweringInfo`, calling-convention assignments, and concrete GMIR copies/loads/stores for arguments, returns, `sret`, indirect passing, tail-call checks, and split/merged register forms.

Important symbols/configuration:
- `addFlagsFromAttrSet`, `getAttributesForArgIdx`, `getAttributesForReturn`, `setArgFlags`: map LLVM attributes onto `ISD::ArgFlagsTy`, including ABI-relevant flags like `sret`, `byval`, `byref`, `preallocated`, `swiftself`, extension hints, pointer addrspace, alignment, byval/byref sizes.
- `lowerCall(...)`: main front-end entry for lowering a `CallBase`; builds `CallLoweringInfo`, decides tail-call eligibility, handles ptrauth/kcfi/deactivation bundles, resolves direct vs indirect callee form, and inserts `sret` demotion when returns cannot be lowered directly.
- `splitToValueTypes`, `buildCopyFromRegs`, `buildCopyToRegs`, `mergeVectorRegsToResultRegs`: type/legalization bridge between ABI-assigned pieces and original LLTs, including scalar/vector splitting, bitcasts, trunc/ext, packed vector element handling, and pointer/int coercions.
- `determineAssignments`, `handleAssignments`, `determineAndHandleAssignments`: central calling-convention pipeline using `CCState`, `CCValAssign`, `ValueAssigner`, and `ValueHandler`.
- `insertSRet*` helpers: explicit stack object creation and load/store plumbing for structure-return demotion or incoming `sret` pointers.
- Tail-call support checks: `parametersInCSRMatch`, `resultsCompatible`, and early `CanBeTailCalled` gating in `lowerCall`.

Dependencies visible here:
- LLVM CodeGen/GlobalISel layers: `MachineIRBuilder`, `MachineRegisterInfo`, `MachineFrameInfo`, `CallingConvLower`, `TargetLowering`, `Utils`.
- IR-side metadata/attributes: `CallBase`, `Function`, operand bundles (`ptrauth`, `kcfi`, `deactivation_symbol`), `MD_callees`.
- ABI/type machinery: `DataLayout`, `EVT`/`MVT`/`LLT`, `CCState`, `CCValAssign`, `ISD::ArgFlagsTy`.

Integration role:
- This is the reusable target-independent substrate beneath target-specific `CallLowering` subclasses. Targets supply assignment logic and actual lowering hooks, while this file normalizes IR attributes/types, orchestrates CC assignment, and emits generic MIR for value shuffling and memory-based passing.
- It also connects several ABI-sensitive features that other GlobalISel stages depend on: pointer authentication metadata, convergence control tokens, `swiftasync/error/self`, byval copies, and `musttail`/tail-call eligibility.

Risks:
- Several explicit gaps/TODOs: missing attribute-to-flag mappings, incomplete vector coercion logic, FIXME on floating-point promotions, and endian-sensitive comments around memory offsets/bitconverts.
- Pointer information is repeatedly reconstructed after `CCValAssign` loses pointerness; this is subtle and easy to break for mixed int/pointer ABIs.
- Tail-call correctness depends on many conditions across attributes, stack usage, CSR matching, and result compatibility; regressions here are likely target- and ABI-specific.
- Indirect/byval/sret paths allocate stack objects and synthesize memory ops; alignment or size mistakes would be ABI-visible.
- Delayed outgoing register assignments are a non-obvious control-flow/split-point workaround for stack protector behavior.

Study notes:
- Read `lowerCall` first, then `determineAssignments`/`handleAssignments`; that gives the control skeleton.
- Track the distinction between `OrigRegs`/`Regs`, `OrigTy`/`ValTy`/`LocTy`, and incoming vs outgoing handlers; most complexity comes from those state transitions.
- `CCValAssign::LocInfo` and `ArgFlagsTy` drive nearly every branch; understanding those enums is key.
- The vector/scalar reconstruction helpers are effectively ABI legalization glue, not generic optimizations.

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/Combiner.cpp`
Purpose: common GlobalISel generic combiner driver. It manages worklist iteration, observer wiring, optional CSE-aware building, DCE, and fixed-point iteration over machine instructions while delegating actual combine rules to `tryCombineAll`.

Important symbols/configuration:
- `GICombinerOptionCategory`: command-line option bucket for enabling/disabling combiner rules; names only available in debug builds.
- `Combiner::WorkListMaintainer` and `WorkListMaintainerImpl<Lvl>`: observer-backed glue between MIR mutations and worklist maintenance. `ObserverLevel` controls behavior:
  - `Basic`: immediate reinsertion only.
  - `DCE`: deferred processing plus dead-code cleanup.
  - `SinglePass`: additionally requeues users and defs for localized propagation.
- Mutation callbacks: `erasingInstr`, `createdInstr`, `changingInstr`, `changedInstr`, plus deferred `appliedCombine()` processing.
- `tryDCE`: trivial-dead check plus debug-info salvage before erase.
- `combineMachineInstrs`: top-level iterative fixed-point driver with initial RPOT-like worklist population, optional first-iteration full DCE, observer installation, and per-function iteration statistics.

Dependencies visible here:
- GlobalISel infrastructure: `Combiner.h`, `CombinerInfo`, `GISelChangeObserver`, `GISelWorkList`, `MachineIRBuilder`, `CSEMIRBuilder`, `CSEInfo`, `GISelValueTracking`.
- CFG traversal and bookkeeping: `post_order`, `SetVector`, `Statistic`.
- Diagnostics/remarks: `MachineOptimizationRemarkEmitter`, `Debug`.

Integration role:
- This is the generic engine used by concrete GlobalISel combiners. It does not encode combine rules itself; it ensures rules can mutate MIR safely while preserving worklist consistency and optional CSE state.
- It sits after/between other GlobalISel stages and can stop early when instruction selection has already failed (`hasFailedISel()`).

Risks:
- Observer correctness is critical. Missing change notifications can leave `CSEInfo` inconsistent; debug-only verification at the end explicitly checks this.
- `changingInstr` intentionally overapproximates lost uses; that is safe but may increase redundant work.
- Deferred insertion/DCE ordering is subtle and designed to preserve top-down processing and valid block split points; careless edits can destabilize convergence or miss combines.
- Full DCE policy depends on `ObserverLvl` and iteration count; behavior differences between modes can hide phase-ordering issues.

Study notes:
- `combineMachineInstrs` is the main entry and best starting point; it explains iteration, worklist construction, observer installation, and stop conditions.
- Then read `WorkListMaintainerImpl` by observer level to understand how combine-induced MIR edits feed back into later worklist processing.
- The use of reverse instruction order inside post-order block traversal is deliberate: combined with `pop_back_val`, it yields top-down RPOT processing.
- The file is infrastructure-heavy; the actual optimization semantics live elsewhere in per-target or rule-specific combiner code.
