## `sources/llvm-project/llvm/lib/CodeGen/LiveDebugValues/InstrRefBasedImpl.cpp`

- Purpose: implements the instruction-reference LiveDebugValues algorithm. It reconstructs two SSA-like problems after register allocation: `machine location -> value` and `debug variable -> value`, then re-materializes concrete `DBG_VALUE`/`DBG_VALUE_LIST` instructions where a variable’s desired value still has a valid machine location.
- Important symbols:
  - `TransferTracker`: final emission layer. Tracks active variable locations inside a block, records transfers/clobbers, handles use-before-def recovery, and emits new debug instructions.
  - `MLocTracker`: models tracked registers/spill slots as dense `LocIdx -> ValueIDNum` tables; handles reg defs, regmasks, spill-slot tracking, and `emitLoc`.
  - `InstrRefBasedLDV`: orchestration class. Builds machine transfer functions, solves dataflow, resolves `DBG_INSTR_REF` and `DBG_PHI`, computes lexical-scope-local variable propagation, then emits transfers.
  - LLVM CLI knobs: `emulate-old-livedebugvalues` changes behavior toward legacy VarLoc semantics; `livedebugvalues-max-stack-slots` caps tracked spill slots to contain memory use.
- Dependencies/configuration:
  - Heavy dependence on LLVM CodeGen IR: `MachineFunction`, `MachineInstr`, `MachineBasicBlock`, `MachineDominatorTree`, `LexicalScopes`, `TargetInstrInfo`, `TargetRegisterInfo`, `TargetFrameLowering`, `TargetLowering`.
  - Uses `IDFCalculatorBase` and `SSAUpdaterImpl` to place/eliminate PHIs and to repair `DBG_PHI`/`DBG_INSTR_REF` SSA after CFG/codegen changes.
  - Entry-value emission is gated by `ShouldEmitDebugEntryValues` and further constrained by parameter-ness, non-inlined scope, expression shape, and register suitability.
- Integration role:
  - `ExtendRanges` is the main entrypoint called by the pass wrapper. It does setup, builds machine-value flow (`produceMLocTransferFunction`, `buildMLocValueMap`), collects variable defs into `VLocTracker`, solves scope-local variable flow (`buildVLocValueMap` / `depthFirstVLocAndEmit`), then inserts final debug instructions with `emitTransfers`.
  - Handles both plain `DBG_VALUE` and `DBG_INSTR_REF`; `DBG_PHI` is treated as metadata describing logical value merges rather than executable PHIs.
- Risks/edge cases:
  - Many correctness assumptions are target-sensitive: spill detection relies on single memoperands / fixed-stack pseudo values, subregister size-offset metadata, and “plain” spill/restore recognizers.
  - Several deliberate fallbacks lose precision: unsupported spill offsets emit undef, unresolved `DBG_PHI`/instr-ref lookups become optimized-out, excessive stack slots stop being tracked, conflicting joins drop locations.
  - Packed identifiers (`ValueIDNum`, `LocIdx`) impose hard bit-width limits on block count, instruction index, and location count.
  - Subtle behavior depends on artificial blocks, RPO ordering, dominance, and block-number `0` as entry/live-in PHI convention.
- Study notes:
  - Read in this order: `ExtendRanges` -> `produceMLocTransferFunction` -> `buildMLocValueMap` -> `buildVLocValueMap` -> `depthFirstVLocAndEmit` -> `TransferTracker`.
  - Keep the terminology straight: machine value != variable value; machine location != variable location.
  - `resolveDbgPHIsImpl` is a self-contained “mini SSA repair” path worth isolating when debugging instr-ref failures.

## `sources/llvm-project/llvm/lib/CodeGen/LiveDebugValues/InstrRefBasedImpl.h`

- Purpose: declares the instr-ref implementation’s data model and APIs. Most of the file defines compact value/location abstractions used to make post-regalloc dataflow tractable.
- Important symbols:
  - `DebugVariableMap`: canonicalizes `DebugVariable` identities into compact `DebugVariableID`s.
  - `LocIdx`: dense handle for a tracked machine location; used as the main table index.
  - `ValueIDNum`: packed `(block, inst, loc)` identifier for a machine value; live-in/PHI values are encoded with instruction `0`.
  - `DbgOp`, `ResolvedDbgOp`, `DbgOpID`, `DbgOpIDMap`, `DbgValue`, `DbgValueProperties`: layered representation of debug operands before and after location resolution.
  - `FuncValueTable`: per-block storage for `LocIdx -> ValueIDNum`, with explicit block-table ejection for memory reduction.
  - `MLocTracker`, `VLocTracker`, `InstrRefBasedLDV`: main engine classes.
- Dependencies/configuration:
  - Pulls shared pass API from `LiveDebugValues.h`; uses LLVM ADTs (`DenseMap`, `IndexedMap`, `UniqueVector`, `SmallMapVector`, `SmallPtrSet`) and CodeGen/DebugInfo types.
  - DenseMap specializations for `LocIdx` and `ValueIDNum` are defined here, so these types are intended for pervasive hash-table use.
- Integration role:
  - This header is the contract between the pass wrapper and the instr-ref engine, and between implementation subcomponents inside the `.cpp`.
  - It exposes only the factory entrypoint indirectly via `InstrRefBasedLDV` inheritance from `LDVImpl`; most helpers are internal but test-visible via `LLVM_ABI_FOR_TEST` and the `InstrRefLDVTest` friend.
- Risks/edge cases:
  - `DbgValue` is intentionally size-capped (`MAX_DBG_OPS == 8`, target size <= 64 bytes); over-wide debug values degrade to `Undef`.
  - `ValueIDNum` and `LocIdx` are bit-packed and assert on overflow assumptions.
  - `FuncValueTable` uses block numbers as direct indexes; sparse or unexpected numbering would be costly or dangerous if invariants were violated elsewhere.
- Study notes:
  - The key mental model is: `DbgValue` tracks abstract variable values, `MLocTracker` tracks concrete machine storage, and `TransferTracker` later joins them.
  - `VLocTracker::considerOverlaps` is the fragment-overlap kill mechanism; that matters for partial-variable correctness.

## `sources/llvm-project/llvm/lib/CodeGen/LiveDebugValues/LiveDebugValues.cpp`

- Purpose: pass registration and implementation selection. This file does not perform dataflow itself; it chooses between the legacy VarLoc engine and the newer instr-ref engine.
- Important symbols/configuration:
  - `ForceInstrRefLDV`: forces instr-ref implementation even for normal `DBG_VALUE` input.
  - `experimental-debug-variable-locations`: user-facing switch controlling default use of instruction-reference variable tracking.
  - `InputBBLimit` and `InputDbgValueLimit`: compile-time guardrails forwarded to the implementation; if both are exceeded, range extension may be disabled.
  - `LiveDebugValuesLegacy` and `LiveDebugValuesPass`: legacy and new-pass-manager wrappers.
  - `debuginfoShouldUseDebugInstrRef`: current default policy enables instr-ref by default on `x86_64` unless explicitly disabled.
- Dependencies:
  - Depends on `LiveDebugValues.h`, pass plumbing (`MachineFunctionPass`, `PassRegistry`, `InitializePasses`), `MachineDominatorTree`, `TargetPassConfig`, and `TargetMachine`.
- Integration role:
  - `LiveDebugValues::run` checks `MF.useDebugInstrRef()` and overrides, builds a dominator tree only for instr-ref mode, then delegates via `LDVImpl::ExtendRanges`.
  - This is the only visible policy layer deciding which backend implementation runs for a machine function.
- Risks/edge cases:
  - Behavior changes by target and command-line flags; debugging pass differences requires checking both `MF.useDebugInstrRef()` and `ForceInstrRefLDV`.
  - Input limits are coarse-grained; they trade completeness for compile-time safety in large functions.
- Study notes:
  - If behavior differs between pipelines, start here to confirm which implementation is active.
  - The pass preserves CFG analyses when it changes only debug instructions.

## `sources/llvm-project/llvm/lib/CodeGen/LiveDebugValues/LiveDebugValues.h`

- Purpose: small shared interface header for LiveDebugValues implementations.
- Important symbols:
  - `LDVImpl`: abstract base class with `ExtendRanges(MachineFunction&, MachineDominatorTree*, bool, unsigned, unsigned)`.
  - Factory functions: `makeVarLocBasedLiveDebugValues()` and `makeInstrRefBasedLiveDebugValues()`.
  - `debuginfoShouldUseDebugInstrRef(const Triple&)`: target/policy hook exposed to the rest of LLVM.
- Dependencies:
  - Forward declarations only; keeps the shared boundary lightweight.
  - Uses an inline namespace `SharedLiveDebugValues` to share symbols between implementations cleanly.
- Integration role:
  - Defines the polymorphic seam used by `LiveDebugValues.cpp` to switch implementations without exposing implementation internals.
  - Encodes the implementation contract: both backends must accept optional dominator-tree support, entry-value policy, and bailout thresholds.
- Risks/edge cases:
  - The interface is intentionally narrow; any cross-implementation feature has to fit through `ExtendRanges`, so per-implementation state sharing is not possible here.
- Study notes:
  - This file is the right starting point for understanding pass architecture, but not algorithmic behavior.
