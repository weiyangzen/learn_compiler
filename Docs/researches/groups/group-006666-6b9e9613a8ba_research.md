## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/GCOVProfiling.cpp`
Purpose: lowers LLVM IR into GCOV-compatible coverage artifacts. It emits `.gcno` notes from debug metadata and injects counter arrays plus runtime writeout/reset plumbing for `.gcda` emission.

Important symbols/configuration:
- `GCOVOptions::getDefault()` derives defaults from `-default-gcov-version` and `-gcov-atomic-counter`.
- `GCOVProfiler` owns module pass flow: `runOnModule`, `emitProfileNotes`, `AddFlushBeforeForkAndExec`, `insertCounterWriteout`, `insertReset`, `emitGlobalConstructor`, `emitModuleInitFunctionPtrs`.
- Data model types: `GCOVFunction`, `GCOVBlock`, `GCOVLines`, plus CFG-side `BBInfo` and `Edge`.
- File format tags/constants: `GCOV_TAG_FUNCTION`, `GCOV_TAG_BLOCKS`, `GCOV_TAG_ARCS`, `GCOV_TAG_LINES`, `GCOV_ARC_ON_TREE`.

Dependencies/integration:
- Relies on `llvm.dbg.cu` and `DISubprogram` / `DebugLoc` to map IR back to files and lines.
- Uses `BlockFrequencyInfo`, `BranchProbabilityInfo`, and `CFGMST` to choose which CFG edges need explicit counters.
- Inserts or references runtime entry points such as `llvm_gcov_init`, `llvm_gcda_start_file`, `llvm_gcda_emit_function`, `llvm_gcda_emit_arcs`, `llvm_gcda_summary_info`, `llvm_gcda_end_file`, `llvm_writeout_files`, `llvm_reset_counters`, and `__gcov_fork`.
- Special-cases XCOFF by emitting init function pointer data instead of a normal ctor call chain.

Risks:
- Coverage fidelity depends heavily on debug info quality; functions without usable line info are skipped.
- Scope-based EH is explicitly unsupported and silently skipped.
- `Funcs` and `FileChecksums` are accumulated at profiler object scope while iterating compile units; the visible code does not show per-CU clearing, so CU/file indexing is worth verifying when studying multi-CU modules.
- `insertCounterWriteout()` iterates `CountersBySP` for every CU file-info record in the visible code, which may be correct only if inputs are already CU-local; that assumption should be checked against the omitted setup.
- `fork`/`exec*` handling changes CFG by splitting blocks and disables MST optimization when present.

Study notes:
- The MST logic is the core optimization: tree edges are inferred, non-tree edges get counters.
- `EdgeDestinations` hashed via `JamCRC` becomes the GCOV CFG checksum/stamp.
- Counter instrumentation happens at `E.Place->getFirstInsertionPt()` and can use atomic or load/add/store updates.
- `mangleName()` shows how LLVM honors `llvm.gcov` metadata overrides before falling back to source filenames.

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/HWAddressSanitizer.cpp`
Purpose: module/function instrumentation pass for HWASan. It tags pointers/memory, inserts access checks, handles stack/global tagging, and wires runtime support for userspace and kernel modes.

Important symbols/configuration:
- Many `cl::opt` flags control policy: `ClInstrumentWithCalls`, `ClInstrumentReads/Writes/Atomics`, `ClInstrumentStack`, `ClUseAfterScope`, `ClGlobals`, `ClUseShortGranules`, `ClInlineAllChecks`, `ClInlineFastPathChecks`, `ClUsePageAliases`, `ClEnableKhwasan`, `ClMatchAllTag`, `ClRecordStackHistory`.
- `HWAddressSanitizer` is the main stateful engine; `sanitizeFunction()` performs per-function rewriting.
- `ShadowMapping` abstracts shadow address computation for fixed/global/ifunc/tls layouts.
- Access checking paths: `insertShadowTagCheck`, `instrumentMemAccessOutline`, `instrumentMemAccessInline`, `instrumentMemIntrinsic`.
- Stack/global handling: `instrumentStack`, `tagAlloca`, `instrumentGlobal`, `instrumentGlobals`, `instrumentPersonalityFunctions`.

Dependencies/integration:
- Consumes analyses from the new PM: `StackSafetyGlobalAnalysis`, `OptimizationRemarkEmitter`, `DominatorTree`, `PostDominatorTree`, `LoopAnalysis`, `TargetLibraryAnalysis`, `ProfileSummaryAnalysis`.
- Uses `memtag` utilities for stack frame metadata, FP/PC access, Android TLS slot handling, lifetime analysis, and debug annotation.
- Emits/uses runtime hooks such as `__hwasan_init`, `__hwasan_tag_memory`, `__hwasan_generate_tag`, `__hwasan_add_frame_record`, `__hwasan_handle_vfork`, `__hwasan_personality_wrapper`, memory-access callbacks, and shadow globals/TLS symbols.
- Creates `.note.hwasan.globals` and `hwasan_globals` metadata so runtime or loader can discover tagged globals.

Risks:
- Behavior is highly target/ABI specific: x86_64, AArch64, RISCV64, Android, ELF, kernel mode, and page-alias mode all diverge.
- Inline failure paths use arch-specific trap asm (`int3`, `brk`, `ebreak`); unsupported architectures fatal.
- `ShadowBase`, `StackBaseTag`, and `CachedFP` are mutable pass state reset after each function; correctness depends on `sanitizeFunction()` fully resetting them.
- Global instrumentation changes symbol layout, alignment, padding, aliasing, and `UnnamedAddr`; code explicitly warns about custom sections and ICF interactions.
- Use-after-scope precision depends on lifetime structure and postdominator reasoning; fallback paths retag more conservatively and may cost more.

Study notes:
- The main fast path is pointer-tag vs shadow-tag compare; short-granule mode adds extra inline checks on the final byte/granule.
- `initializeModule()` is the configuration nexus: it computes tagging policy, runtime assumptions, mapping mode, and whether globals/personality functions are enabled.
- `selectiveInstrumentationShouldSkip()` mixes profile-hotness and random sampling to suppress instrumentation on some functions.
- `createHwasanNote()` is important for DSO correctness; it avoids constructor-order problems for global tagging.

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/IndirectCallPromotion.cpp`
Purpose: turns profiled indirect calls into guarded direct calls, using either plain callee comparison or vtable-based comparison for virtual dispatch.

Important symbols/configuration:
- Debug/tuning flags include `DisableICP`, `ICPCutOff`, `ICPCSSkip`, `ICPAllowDecls`, `ICPAllowHotOnly`, `ICPAllowCandidateSkip`, `ICPLTOMode`, `ICPSamplePGOMode`, `ICPCallOnly`, `ICPInvokeOnly`, `ICPVTablePercentageThreshold`, `ICPMaxNumVTableLastCandidate`, `ICPIgnoredBaseTypes`.
- `IndirectCallPromoter` owns candidate selection and transformation.
- `PromotionCandidate` stores target function/count and, for virtual calls, associated vtable GUID counts plus address points.
- `computeVirtualCallSiteTypeInfoMap()` precomputes virtual-call metadata from `llvm.type.test` users and devirtualization analysis.
- Core transforms: `tryToPromoteWithFuncCmp`, `tryToPromoteWithVTableCmp`, `pgo::promoteIndirectCall`.

Dependencies/integration:
- Reads value profiling metadata via `ICallPromotionAnalysis` and `getValueProfDataFromInst`.
- Uses `InstrProfSymtab` to resolve profiled GUIDs to `Function` or `GlobalVariable`.
- Integrates with devirtualization/type metadata utilities: `findDevirtualizableCallsForTypeTest`, `PGOIndirectCallVisitor::tryGetVTableInstruction`, `getFunctionAtVTableOffset`, `MD_type` metadata.
- Updates profile metadata after transformation with `annotateValueSite`; in SamplePGO mode it also annotates created direct calls.

Risks:
- Candidate selection is greedy and stops at first non-promotable target unless `ICPAllowCandidateSkip` is enabled.
- Vtable-based promotion assumes profile consistency between function counts and vtable counts; if `CandidateVTableCount` falls below the percentage threshold, it bails out.
- `tryToPromoteWithVTableCmp()` subtracts from `ICallProfDataRef[Index].Count` using `std::max(...)`, which saturates to zero aggressively; worth double-checking because it is easy to misread as a bug-prone update.
- Instruction sinking after vtable compare is intentionally conservative and can miss opportunities when memory writes or multi-block uses exist.
- Symbol resolution can fail under cross-binary/sample-profile mismatch or ThinLTO import differences; the pass emits remarks and skips.

Study notes:
- Virtual-call support is layered on top of ordinary ICP rather than replacing it.
- Profitability is not purely count-based; it also caps number of vtable comparisons because each extra compare extends the hot path.
- Metadata maintenance is a major part of correctness: both callsite function profiles and vtable load profiles are rewritten after promotion.

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/InstrProfiling.cpp`
Purpose: lowers frontend `instrprof_*` intrinsics into concrete counters, coverage bytes, value-profiling runtime calls, MC/DC bitmaps, registration hooks, and profile metadata sections.

Important symbols/configuration:
- Major flags: `ProfileCorrelate`, `RuntimeCounterRelocation`, `ValueProfileStaticAlloc`, `AtomicCounterUpdateAll`, `AtomicCounterUpdatePromoted`, `AtomicFirstCounter`, `ConditionalCounterUpdate`, `DoCounterPromotion`, `SampledInstr`, `SampledInstrPeriod`, `SampledInstrBurstDuration`.
- `InstrLowerer` is the main lowering engine; `lower()` orchestrates per-function lowering plus module section/runtime emission.
- `PerFunctionProfileData` tracks counters, data vars, bitmaps, and value-site counts per function name global.
- Counter promotion helpers: `PGOCounterPromoterHelper` and `PGOCounterPromoter`.
- Sampling support is explicit in `doSampling()` and `createProfileSamplingVar()`.

Dependencies/integration:
- Uses `InstrProf` section/layout macros from `InstrProfData.inc` to construct ABI-stable profiling globals.
- Depends on `TargetLibraryInfo`, `LoopInfo`, `DominatorTree`, `BranchProbabilityInfo`, `BlockFrequencyInfo`, `SSAUpdater`, and `ModuleUtils`.
- Emits runtime-facing globals/functions such as profile data/counter/name sections, registration functions, runtime hook variable, and init ctor.
- Supports value profiling and vtable profiling, plus profile correlation modes (`NONE`, `DEBUG_INFO`, `BINARY`).

Risks:
- Runtime relocation behavior is target-sensitive and disabled on Mach-O; address computation paths differ for counters vs bitmaps.
- Sampling rewrites CFG around every intrinsic; interaction with promotion and later passes is intentional but nontrivial.
- Counter/data linkage/comdat handling is full of object-format conditionals; correctness depends on ELF/COFF/Mach-O/XCOFF/NVPTX nuances.
- Value profiling is explicitly unsupported with lightweight correlation modes in visible code paths.
- `createDataVariable()` contains many ABI assumptions about relative pointers, section reachability, and whether profile data is referenced by code.

Study notes:
- The visible code splits work into two layers: per-intrinsic lowering (`lowerIncrement`, `lowerCover`, `lowerValueProfileInst`, `lowerMCDCTestVectorBitmapUpdate`) and module materialization (`emitVNodes`, `emitNameData`, `emitRegistration`, `emitInitialization`).
- Counter promotion is loop-based load/store hoisting after lowering, not during intrinsic expansion.
- Coverage counters use byte arrays initialized to all ones, then store zero on execution; regular PGO counters use `i64` arrays.
- `setupProfileSection()` plus `maybeSetComdat()` are key to understanding how profiling metadata survives linker GC and COMDAT deduplication across formats.
