## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64StackTagging.cpp`
Purpose: IR-level `FunctionPass` that instruments stack allocas for AArch64 MTE-style stack tagging when a function has `Attribute::SanitizeMemTag`.

Important symbols/configuration:
- Hidden flags control behavior: `stack-tagging-merge-init`, `stack-tagging-use-stack-safety`, `stack-tagging-merge-init-scan-limit`, `stack-tagging-merge-init-size-limit`, `stack-tagging-record-stack-history`.
- `kTagGranuleSize = Align(16)` hard-codes tag granularity.
- `InitializerBuilder` merges simple stores/memsets into tagged initialization using `aarch64_settag`, `aarch64_settag_zero`, and `aarch64_stgp`.
- `insertBaseTaggedPointer()` emits `aarch64_irg_sp`, optionally records stack history in a Darwin/Android TLS ring buffer, and produces the base tagged pointer.
- `runOnFunction()` builds `memtag::StackInfo`, rewrites interesting allocas to `aarch64_tagp`, inserts tag/untag calls, and annotates debug records.

Dependencies/integration:
- Depends on LLVM IR analyses: `AAResults`, `DominatorTree`, `PostDominatorTree`, `LoopInfo`, `OptimizationRemarkEmitter`, optional `StackSafetyGlobalInfo`.
- Uses `memtag::*` helpers from `MemoryTaggingSupport.h`.
- Integrated from the AArch64 target pipeline as an IR pass before instruction selection.

Risks:
- Explicit FIXME: no MTE-extension capability check in this file.
- Initializer merging only runs for little-endian targets, small allocas, non-`optnone` functions, and within a scan window; otherwise it falls back.
- `collectInitializers()` bails on non-simple/unknown memory effects, so behavior is intentionally conservative.
- `return_twice` handling degrades to tag-at-entry / untag-at-all-returns and deletes lifetime intrinsics, which changes lifetime structure.
- Stack history recording is target/OS-specific and hidden behind defaults/flags.

Study notes:
- Read `InitializerBuilder::generate()` first; it explains how zero, undef, and paired 8-byte stores become tag-aware initialization calls.
- The pass has two lifetime modes: “standard lifetime” using `lifetime.start/end`, and fallback whole-function tagging when lifetime analysis is unsafe.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64StackTaggingPreRA.cpp`
Purpose: pre-register-allocation machine pass that cleans up AArch64 stack-tagging pseudos and reduces their register cost.

Important symbols/configuration:
- Hidden flags: `stack-tagging-unchecked-ld-st` (`never/safe/always`) and `stack-tagging-first-slot-opt`.
- `ReTags` collects `AArch64::TAGPstack` pseudos.
- `mayUseUncheckedLoadStore()` decides whether tagged load/store uses can be rewritten safely based on frame shape.
- `uncheckUsesOf()` recursively follows copy chains and converts eligible memory ops from tagged-register addressing back to frame-index operands marked `AArch64II::MO_TAGGED`.
- `findFirstSlotCandidate()` scores `(FI, Tag)` pairs and tries to pin one tagged slot at base offset 0 so `ADDG` materialization can be removed.
- If the chosen slot already has tag 0, or after tag swapping, `TAGPstack` can become a simple `COPY`.

Dependencies/integration:
- Uses `MachineFunction`, `MachineFrameInfo`, `MachineRegisterInfo`, `AArch64FunctionInfo`, `AArch64InstrInfo`, `AArch64RegisterInfo`.
- Runs in the ILP/mid-machine pipeline before regalloc; both legacy and new-pass-manager entry points are provided.

Risks:
- “Safe” unchecked load/store mode uses a coarse frame-size estimate (`< 0xf00`) and rejects var-sized allocas; it is conservative but heuristic.
- Recursive copy-following in `uncheckUsesOf()` assumes SSA virtual-register structure is well-formed.
- First-slot optimization mutates tag assignments across slots; correctness depends on tags being interchangeable at this phase.
- Preallocated local-stack objects are excluded from first-slot pinning.

Study notes:
- The pass does not create stack tags; it canonicalizes uses of existing `TAGPstack` pseudos.
- The scoring logic intentionally ignores STG-family uses and focuses on uses that still benefit from a zero-offset tagged base.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64StorePairSuppress.cpp`
Purpose: machine pass that marks some floating-point stores as ineligible for store-pair formation when pairing would worsen scheduling/resource pressure.

Important symbols/configuration:
- `shouldAddSTPToBlock()` compares resource length before/after replacing two `STRDui` with one `STPDi` using `MachineTraceMetrics` and the target scheduling model.
- `isNarrowFPStore()` matches narrow FP store opcodes (`STRSui`, `STRDui`, `STURSi`, `STURDi`).
- `runOnMachineFunction()` scans blocks for consecutive same-base narrow FP stores and calls `TII->suppressLdStPair(MI)` when pairing should be suppressed.

Dependencies/integration:
- Depends on `MachineTraceMetricsWrapperPass`, `AArch64InstrInfo`, `AArch64Subtarget`, `TargetSchedModel`.
- Runs as a machine optimization pass in the AArch64 ILP stage before the main load/store pair optimizer.

Risks:
- Heuristic only considers consecutive same-base narrow FP stores within one block; it is not a complete pairing analysis.
- If scheduling classes are variant/invalid, the pass silently falls back to allowing pairing.
- The function returns `false` even though it mutates internal `MachineMemOperand` flags; that is intentional here but easy to misread during debugging.

Study notes:
- This is a profitability guard pass, not the pairing pass itself.
- The key idea is resource-height sensitivity: STP helps in load/store-limited blocks but can hurt in FP-limited blocks.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64Subtarget.cpp`
Purpose: implements AArch64 subtarget construction, CPU-family-specific tuning properties, feature/policy queries, and several relocation/scheduling decisions.

Important symbols/configuration:
- Hidden options include `aarch64-early-ifcvt`, `aarch64-use-tbi`, `aarch64-macho-enable-nonlazybind`, `aarch64-use-aa`, vector insert/extract base-cost override, reserved-reg lists, LR auth-check override, jump-table minimum, streaming hazard size, `sve-vscale-for-tuning`, subreg-liveness toggle, `sve-use-scalar-inc-vl`.
- `initializeProperties()` hard-codes many per-CPU defaults: alignment, cache line size, prefetch settings, vectorization thresholds, `VScaleForTuning`, jump-table size, etc.
- Constructor wires up GlobalISel components: `AArch64CallLowering`, `InlineAsmLowering`, `AArch64LegalizerInfo`, `AArch64RegisterBankInfo`, instruction selector.
- `ClassifyGlobalReference()` and `classifyGlobalFunctionReference()` decide GOT/direct/tagged-global operand flags.
- `supportsAddressTopByteIgnored()`, `useAA()`, `useScalarIncVL()`, `getAuthenticatedLRCheckMethod()`, `getPtrAuthBlockAddressDiscriminatorIfEnabled()` expose target policy decisions.

Dependencies/integration:
- Central dependency for codegen decisions across frame lowering, instruction selection, scheduling, GlobalISel, pointer authentication, and relocation lowering.
- Works with `AArch64TargetMachine`, `AArch64TargetLowering`, `AArch64InstrInfo`, and generated `AArch64GenSubtargetInfo.inc`.

Risks:
- Many behaviors are policy knobs, not pure hardware facts; hidden command-line flags can materially change backend behavior.
- CPU-property initialization is hard-coded by processor family rather than purely feature-driven, so adding new CPUs requires careful maintenance.
- Tagged globals are forced through the GOT, and non-function globals may use `MO_TAGGED`; relocation handling depends on later pseudo expansion.
- TBI support is intentionally gated by both a flag and OS-version checks.

Study notes:
- This file is where target “personality” lives: tuning, ABI quirks, relocation policy, scheduling defaults.
- Pair with the header to separate stored state from computed policy.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64Subtarget.h`
Purpose: declaration of the `AArch64Subtarget` object, which is the main per-subtarget/per-function query surface for AArch64 backend code.

Important symbols/configuration:
- `ARMProcFamilyEnum` and the generated feature booleans define hardware capability state.
- Stores tuning/state fields such as cache/prefetch parameters, loop/function alignment, jump-table limits, register reservation bitvectors, streaming/SVE bounds, `VScaleForTuning`, `DefaultSVETFOpts`, `EnableSubregLiveness`.
- Exposes GlobalISel components via `getCallLowering()`, `getInlineAsmLowering()`, `getInstructionSelector()`, `getLegalizerInfo()`, `getRegBankInfo()`.
- Rich query API covers streaming/SVE availability, vectorization eligibility, register reservations, TBI, OS/binformat predicates, AA usage, global-reference classification, scheduling policy, pointer-auth checks, Swift async frame behavior, and tail-folding defaults.

Dependencies/integration:
- Includes major AArch64 backend interfaces: frame lowering, lowering, instr info, pointer auth, register info, selection DAG info.
- Used throughout AArch64 codegen as the authoritative source for feature/tuning/ABI decisions.

Risks:
- Some helpers encode conservative policy rather than raw capability, e.g. `getMinVectorRegisterBitWidth()` can return 0 and effectively disable vectorization in streaming-unsafe contexts.
- The override `classifyGlobalFunctionReference(const GlobalValue *)` is a compatibility stub returning 0; callers need the overload taking `TargetMachine`.
- Register reservation state is split across “reserved always” and “reserved for RA”, which matters when interpreting availability.

Study notes:
- The header is dense but useful as an index of all AArch64 backend decision points.
- Many later passes query these methods instead of checking features directly; understanding those helpers is more important than memorizing fields.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SystemOperands.td`
Purpose: TableGen source defining symbolic AArch64 system operands, barrier options, cache/TLB maintenance aliases, PState/SVCR operands, system registers, and related searchable lookup tables.

Important symbols/configuration:
- Uses `SearchableTable.td` plus `GenericEnum`, `GenericTable`, and `SearchIndex` to generate lookup tables by name/encoding.
- Defines feature predicates like `HasCCPP`, `HasPAN`, `HasPsUAO`, `HasCONTEXTIDREL2`.
- Major operand classes include `AT`, `DB`, `DBnXS`, `DC`, `IC`, `ISB`, `TSB`, `PRFM`, `SVEPRFM`, `RPRFM`, `SVEPREDPAT`, `PStateImm0_15`, `PStateImm0_1`, `SVCR`, `PSB`, `BTI`, `TLBI`, `TLBIP`, `PLBI`, `SysReg`, `GIC`, `GSB`, `GICR`.
- `SysReg` / `RWSysReg` / `ROSysReg` / `WOSysReg` enumerate large sets of architected registers with encodings and feature guards.
- Multiclasses such as `TLBITableBase` and `PLBI` compress repetitive alias families into generated tables.

Dependencies/integration:
- Declaratively depends on AArch64 feature names (`AArch64::Feature...`) exposed elsewhere.
- Feeds generated lookup/validation data used by assembly parsing, alias resolution, instruction encoding/decoding, and system-operand semantic checks.

Risks:
- The file is encoding-heavy and repetitive; collisions or wrong feature guards are easy to introduce and hard to spot manually.
- Some tables build stringified `RequiresStr` or lists of requirements; those conventions must stay consistent with consumers.
- Alias families (`TLBI`, `PLBI`, system-register variants across ELs/features) multiply maintenance cost when the ISA evolves.

Study notes:
- Treat this as schema/data, not algorithmic code.
- The recurring pattern is: define a compact class, generate a searchable table, then instantiate many entries with feature gating.
- The visible subset includes extensive newer ISA coverage: MTE, SME, GICv5, S1POE2, v9.x system registers.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64TargetMachine.cpp`
Purpose: defines the AArch64 `TargetMachine`, target registration, subtarget caching, scheduler construction, and most of the AArch64 pass pipeline.

Important symbols/configuration:
- Large set of hidden pipeline knobs: CCMP, branch tuning, copy propagation, machine combiner, store-pair suppression, constant promotion, LOH, dead-def elimination, load/store opt, atomic tidy, early if-conversion, GEP opt, select opt, jump-table compression, loop prefetch, GlobalISel threshold, SME peephole, branch targets, SVE vector min/max, streaming forcing, GISel load/store opts, sink+fold, machine pipeliner, SRLT mitigation.
- `LLVMInitializeAArch64Target()` registers the target machines and all AArch64 passes.
- `getEffectiveRelocModel()` / `getEffectiveAArch64CodeModel()` encode AArch64-specific defaults and restrictions.
- Constructor configures object-file lowering, TLS size bounds, GlobalISel enablement, outliner/debug-entry-value/CFI capabilities.
- `getSubtargetImpl()` builds a cache key from CPU/tune/features/SVE range/streaming/minsize, creates `AArch64Subtarget`, and rejects streaming functions without SME.
- `AArch64PassConfig` wires the pipeline: IR passes, GlobalISel stages, machine SSA opts, ILP opts, pre/post regalloc, pseudo expansion, speculation hardening, pointer auth, branch targets, etc.

Dependencies/integration:
- Central integration point tying together `AArch64Subtarget`, pass registration, GlobalISel, schedulers, object-file lowering, and MIR function info.
- Notably inserts `createAArch64StackTaggingPass()` in IR and `createAArch64StackTaggingPreRALegacyPass()` in machine optimization.

Risks:
- Pipeline behavior is heavily option-dependent; debugging backend differences requires checking these hidden flags.
- GlobalISel enablement logic is subtle and depends on target support, opt level, flags, and code model.
- The subtarget cache key is manual string concatenation; correctness relies on including every property that affects subtarget state.
- Some target defaults are platform-specific hard stops, e.g. Darwin/Windows PIC, Mach-O large-model restrictions, streaming requiring SME.

Study notes:
- This file is the best map of “when does this AArch64 pass run?”
- For stack-tagging and store-pair questions, this file shows exact pipeline placement relative to selection, regalloc, and pseudo expansion.
