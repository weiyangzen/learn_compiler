## `sources/llvm-project/llvm/lib/CodeGen/WinEHPrepare.cpp`
- Purpose: lowers LLVM IR Windows EH into backend-oriented funclet form for scoped MSVC personalities, including funclet coloring, block cloning, PHI demotion, cleanup pruning, and state-number computation for C++ EH, SEH, and CLR EH.
- Important symbols/config: `WinEHPrepareImpl`, legacy `WinEHPrepare` pass, NPM `WinEHPreparePass`; hidden opts `disable-demotion`, `disable-cleanups`, `demote-catchswitch-only`; major helpers include `colorFunclets`, `cloneCommonBlocks`, `demotePHIsOnFunclets`, `removeImplausibleInstructions`, `calculate*StateNumbers`, and `WinEHFuncInfo::addIPToStateRange`.
- Dependencies/integration: uses IR EH constructs (`CatchSwitchInst`, `CatchPadInst`, `CleanupPadInst`, `InvokeInst`), CFG utilities (`SplitEdge`, `removeUnreachableBlocks`, `SSAUpdater`, cloning/remap helpers), and populates `WinEHFuncInfo` tables consumed later by Windows EH codegen/unwind emission.
- Risks/study notes: code is stateful and mutation-heavy; correctness depends on monochromatic funclets after cloning, careful PHI spill/load insertion, and unwind-state propagation. Several paths explicitly fatal on unsupported nested exceptional actions in cleanup funclets. Async EH support is separate and driven by module flag `eh-asynch`.

## `sources/llvm-project/llvm/lib/CodeGen/WindowScheduler.cpp`
- Purpose: implements a pre-RA “window scheduling” software pipelining algorithm by triplicating a loop header MBB, trying multiple folded scheduling offsets, estimating II, and expanding the best result through `ModuloScheduleExpander`.
- Important symbols/config: statistics counters plus hidden knobs `window-search-num`, `window-search-ratio`, `window-ii-coeff`, `window-region-limit`, `window-diff-limit`, `window-ii-limit`; main flow is `run() -> initialize() -> preProcess() -> search/analyseII()/schedulePhi()/updateScheduleResult() -> expand()`.
- Dependencies/integration: relies on `MachineLoop`, `MachineSchedContext`, `LiveIntervals`, `ScheduleDAGInstrs`, `ResourceManager`, target hooks like `enableWindowScheduler()`, `analyzeLoopForPipelining()`, `isSchedulingBoundary()`, and `shouldIgnoreForPipelining()`.
- Risks/study notes: strict preconditions reject physical-reg defs, loop-carried phis, boundary/special MIs, or missing LIS. Triple-MBB register remapping and anti-register handling around phis are subtle; `serializeInputs`-style bugs do not apply here, but schedule validity hinges on `TriToOri`/`OriToCycle` consistency and live interval repair after every structural restore.

## `sources/llvm-project/llvm/lib/CodeGen/WindowsSecureHotPatching.cpp`
- Purpose: marks selected functions for Windows Secure Hot-Patching and rewrites global-variable accesses inside marked functions through mutable `__ref_*` indirection globals so patched/unpatched code can share storage.
- Important symbols/config: module pass `WindowsSecureHotPatching`; CLI inputs `ms-secure-hotpatch-functions-file` and `ms-secure-hotpatch-functions-list`; core helpers are `globalVariableNeedsRedirect`, `getOrCreateRefVariable`, `searchConstantExprForGlobalVariables`, and `rewriteGlobalVariablesInConstant`.
- Dependencies/integration: runs in `doInitialization()` before CodeView hotpatch metadata collection; uses IRBuilder, debug info (`DIBuilder`), diagnostics, constant-expression lowering, and string/line-buffer utilities. The pass only rewrites functions with `marked_for_windows_hot_patching`.
- Risks/study notes: best-effort by design; constant-expression rewriting inserts instructions at entry, not near original use; pointer-containing constant globals are treated as needing redirect; several invariants are documented as unsupported, especially cases involving const globals that indirectly reference mutable globals.

## `sources/llvm-project/llvm/lib/CodeGen/XRayInstrumentation.cpp`
- Purpose: machine-level XRay instrumentation pass that inserts patchable entry/exit/tail-call pseudo-instructions according to function attributes and target return conventions.
- Important symbols/config: `InstrumentationOptions`, `XRayInstrumentation`, legacy and NPM pass wrappers; attribute logic centers on `function-instrument=xray-always|xray-never`, `xray-ignore-loops`, `xray-instruction-threshold`, `xray-skip-entry`, and `xray-skip-exit`.
- Dependencies/integration: consumes `MachineFunction`, `MachineDominatorTree`, `MachineLoopInfo`, `TargetInstrInfo`, target triple, and `TargetOpcode::{PATCHABLE_FUNCTION_ENTER, PATCHABLE_FUNCTION_EXIT, PATCHABLE_RET, PATCHABLE_TAIL_CALL}`; preserves CFG analyses.
- Risks/study notes: instrumentation policy depends on machine-instruction count plus loop presence unless forced. Exit handling is architecture-specific: some targets replace returns, others prepend exit sleds. Tail-call handling is selectively enabled, and unsupported XRay targets emit a diagnostic instead of mutating code.

## `sources/llvm-project/llvm/lib/CodeGenTypes/CMakeLists.txt`
- Purpose: defines `LLVMCodeGenTypes`, the component library providing the implementation of MVT/LLT support visible here through `LowLevelType.cpp`.
- Important symbols/config: source list is only `LowLevelType.cpp`; tablegen dependency `vt_gen`; link dependency `Support`.
- Dependencies/integration: comment notes this library sits on a dependency-sensitive path because target TableGen outputs depend on it.
- Risks/study notes: build graph ordering matters more than source complexity here; changes to deps can ripple into target tablegen build sequencing.

## `sources/llvm-project/llvm/lib/CodeGenTypes/LowLevelType.cpp`
- Purpose: implements non-header-heavy `LLT` behavior, especially `LLT(MVT)` conversion and textual printing/dumping.
- Important symbols/config: static flag `LLT::ExtendedLLT`; helper `getFpSemanticsForMVT`; constructor branches between legacy compact behavior and richer typed behavior (`INTEGER`, `FLOAT`, `VECTOR_INTEGER`, `VECTOR_FLOAT`, etc.); `print()` encodes LLT text forms.
- Dependencies/integration: depends on `llvm/CodeGenTypes/LowLevelType.h`, `MVT`, `ElementCount`, and `raw_ostream`; this is foundational GlobalISel/codegen type plumbing.
- Risks/study notes: behavior materially changes with global `ExtendedLLT`; invalid/scalable-target-ext cases collapse to `Kind::INVALID`. The constructor intentionally treats aggregates like scalars for GlobalISel purposes.

## `sources/llvm-project/llvm/lib/DTLTO/CMakeLists.txt`
- Purpose: defines `LLVMDTLTO`, the Distributed ThinLTO support library.
- Important symbols/config: source list contains `DTLTO.cpp`; link components are `BinaryFormat`, `Core`, `LTO`, `Object`, and `Support`.
- Dependencies/integration: this is the build entry point for distributed ThinLTO support code.
- Risks/study notes: minimal file, but component linkage shows the implementation spans archive/object inspection and LTO orchestration.

## `sources/llvm-project/llvm/lib/DTLTO/DTLTO.cpp`
- Purpose: implements helper logic for Distributed ThinLTO input preparation, especially normalizing module IDs and materializing archive/FatLTO members into distributable bitcode files.
- Important symbols/config: local helpers `save`, `normalizePath`, `computeThinArchiveMemberPath`; public methods shown are `lto::DTLTO::isThinArchive`, `addInput`, `serializeInputsForDistribution`, and `cleanup`.
- Dependencies/integration: ties together `lto::InputFile`, `BitcodeModule`, archive magic detection, path/process utilities, temp-file cleanup on signal, and Windows-specific long-path expansion.
- Risks/study notes: `addInput()` rewrites module identifiers depending on archive/FatLTO state; serialization cleanup is gated by `SaveTemps`. Visible code has a likely mismatch in `serializeInputsForDistribution()`/`cleanup()` using `Input->getName()` where comments say output is named after module ID, so that path contract is worth checking in headers/callers.

## `sources/llvm-project/llvm/lib/DWARFCFIChecker/CMakeLists.txt`
- Purpose: defines the `LLVMDWARFCFIChecker` component library.
- Important symbols/config: sources are `DWARFCFIAnalysis.cpp`, `DWARFCFIFunctionFrameAnalyzer.cpp`, `DWARFCFIFunctionFrameStreamer.cpp`, `DWARFCFIState.cpp`; additional headers point at `${LLVM_MAIN_INCLUDE_DIR}/llvm/MCA`; links `MC`, `DebugInfoDWARFLowLevel`, `Support`.
- Dependencies/integration: build file shows this checker sits at the MC/debug-unwind layer, not IR/codegen proper.
- Risks/study notes: MCA include path is notable; otherwise straightforward component assembly.

## `sources/llvm-project/llvm/lib/DWARFCFIChecker/DWARFCFIAnalysis.cpp`
- Purpose: validates whether emitted CFI updates are consistent with machine-instruction register writes by comparing previous and current DWARF unwind rows per instruction.
- Important symbols/config: `CFARegOffsetInfo`, `getCFARegOffsetInfo`, `getUnwindRuleRegSet`, `DWARFCFIAnalysis::update`, `checkRegDiff`, and `checkCFADiff`; constructor seeds initial unwind state, marks tracked regs as `same_value`, and applies prologue directives.
- Dependencies/integration: uses `DWARFCFIState`, DWARF low-level unwind rows, `MCInstrInfo`, `MCRegisterInfo`, helper register utilities from `Registers.h`, and `MCContext` diagnostics for warnings/errors.
- Risks/study notes: many validation cases intentionally degrade to warnings because expression support and full structural/rule-delta checking are incomplete. Initial assumptions are explicitly marked TODOs, so diagnostics may be conservative or imprecise around initial frame state semantics.

## `sources/llvm-project/llvm/lib/DWARFCFIChecker/DWARFCFIFunctionFrameAnalyzer.cpp`
- Purpose: thin frame-lifecycle adapter that owns a stack of `DWARFCFIAnalysis` instances and routes per-instruction/directive updates into the current frame analysis.
- Important symbols/config: `startFunctionFrame`, `emitInstructionAndDirectives`, `finishFunctionFrame`, and destructor assertion that all frames were closed.
- Dependencies/integration: depends on the surrounding receiver/streamer machinery to feed instructions and CFI directives in frame order.
- Risks/study notes: correctness is stack-discipline dependent; unmatched frame starts/ends trip assertions rather than recover.

## `sources/llvm-project/llvm/lib/DWARFCFIChecker/DWARFCFIFunctionFrameStreamer.cpp`
- Purpose: intercepts streamed machine instructions and CFI frame events, batches directives with the preceding instruction, and forwards them to a `Receiver` implementing frame analysis.
- Important symbols/config: `updateReceiver`, `emitInstruction`, `emitCFIStartProcImpl`, `emitCFIEndProcImpl`; tracks `FrameIndices`, `LastInstructions`, and `LastDirectiveIndices` per nested frame.
- Dependencies/integration: extends `MCStreamer` behavior around DWARF frame info, reading `getDwarfFrameInfos()` and translating assembler-emission timing into analyzer callbacks.
- Risks/study notes: current `startFunctionFrame` call hardcodes `false` for `IsEH` with a TODO, so EH/non-EH distinction is visibly incomplete. The logic assumes directives belong either to prologue or the immediately previous instruction.

## `sources/llvm-project/llvm/lib/DWARFCFIChecker/DWARFCFIState.cpp`
- Purpose: maintains a current `dwarf::UnwindRow` by converting one `MCCFIInstruction` at a time into a single-instruction `dwarf::CFIProgram` and applying `parseRows`.
- Important symbols/config: `getCurrentUnwindRow`, `update`, and `convert`; `convert` maps many `MCCFIInstruction::Operation` variants onto DWARF CFA opcodes and issues warnings for unsupported ones.
- Dependencies/integration: uses DWARF low-level parsing, `MCContext` diagnostics, target triple arch selection for `CFIProgram`, and feeds the higher-level checker.
- Risks/study notes: `.cfi_remember_state`/`.cfi_restore_state`, DWARF expressions, and several LLVM-specific vector/register directives are intentionally unsupported. Relative operations depend on existing initiated CFA state and assert otherwise.

## `sources/llvm-project/llvm/lib/DWARFCFIChecker/Registers.h`
- Purpose: header-only helpers defining which registers the DWARF CFI checker tracks and how subregisters collapse to super-registers.
- Important symbols/config: `isSuperReg`, `getSuperRegs`, `getTrackingRegs`, and `getSuperReg`; filtering excludes artificial and constant registers.
- Dependencies/integration: uses `MCRegisterInfo` iteration over register classes and underpins register normalization in `DWARFCFIAnalysis`.
- Risks/study notes: “super register” semantics are central to the checker’s abstraction; multiple reg-class enumeration followed by sort/unique means duplicates are expected and intentionally normalized.

## `sources/llvm-project/llvm/lib/DWARFLinker/CMakeLists.txt`
- Purpose: defines the base `LLVMDWARFLinker` component and includes `Classic` and `Parallel` subdirectories.
- Important symbols/config: sources `DWARFLinkerBase.cpp` and `Utils.cpp`; additional headers `${LLVM_MAIN_INCLUDE_DIR}/llvm/DWARFLinker`; depends on `intrinsics_gen`; links `BinaryFormat`, `CodeGen`, `DebugInfoDWARF`, `Object`, `Support`.
- Dependencies/integration: this is the shared DWARF linker layer on which variant implementations are built.
- Risks/study notes: presence of both Classic and Parallel sub-builds indicates split implementations behind common base utilities.

## `sources/llvm-project/llvm/lib/DWARFLinker/Classic/CMakeLists.txt`
- Purpose: defines the `LLVMDWARFLinkerClassic` component for the classic DWARF linker implementation.
- Important symbols/config: sources `DWARFLinkerCompileUnit.cpp`, `DWARFLinkerDeclContext.cpp`, `DWARFLinker.cpp`, `DWARFStreamer.cpp`; depends on `intrinsics_gen`; links pthreads plus a broad set of LLVM components including `AsmPrinter`, `CodeGenTypes`, `DebugInfoDWARFLowLevel`, `MC`, and `TargetParser`.
- Dependencies/integration: explicitly depends on the base `DWARFLinker` component and adds classic-specific streaming/emission dependencies.
- Risks/study notes: threading linkage (`${LLVM_PTHREAD_LIB}`) is the main build-level distinction visible here; otherwise this file mostly documents the classic implementation’s dependency surface.
