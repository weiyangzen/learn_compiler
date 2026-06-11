## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/SnippetFile.cpp`
- Purpose: parses an asm snippet file into one `BenchmarkCode`, using normal MC asm parsing plus `LLVM-EXEGESIS-*` comment directives as metadata.
- Important symbols: `BenchmarkCodeStreamer` captures `emitInstruction()` output and `HandleComment()` annotations for `DEFREG`, `LIVEIN`, `MEM-DEF`, `MEM-MAP`, `SNIPPET-ADDRESS`, and `LOOP-REGISTER`; `readSnippets()` wires `MemoryBuffer`, `SourceMgr`, `MCContext`, `MCAsmParser`, and target asm parser together.
- Dependencies: tightly coupled to `LLVMState`, `ExegesisTarget`, LLVM MC parser/streamer infrastructure, and `BenchmarkCode`/`RegisterValue`/`MemoryValue` structures from exegesis.
- Integration role: this is the file-backed path used by `llvm-exegesis` when `--snippets-file` is supplied; it also seeds `LoopRegister` from the target default before comment overrides.
- Risks: several directive parsers use `std::stol` with no local error handling; `MEM-DEF` odd-byte validation prints an error but does not increment `InvalidComments` or abort that directive; Linux page-size validation is platform-conditional, so behavior differs across hosts.
- Study notes: the parser only returns a single-element `std::vector<BenchmarkCode>` today, so multi-snippet files are not implemented here.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/SnippetFile.h`
- Purpose: small interface header exposing `readSnippets`.
- Important symbols: `Expected<std::vector<BenchmarkCode>> readSnippets(const LLVMState &, StringRef Filename);`.
- Dependencies: includes `BenchmarkCode.h`, `BenchmarkRunner.h`, `LlvmState.h`, and LLVM `Error` support; consumers need LLVM `StringRef` via transitive includes.
- Integration role: public entry point used by the `llvm-exegesis` driver for snippet-file benchmarking.
- Study notes: header comments define snippet files as asm plus metadata comments; implementation details live entirely in `SnippetFile.cpp`.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/SnippetGenerator.cpp`
- Purpose: shared machinery for turning instruction templates into runnable benchmark configurations, including register forbidding, operand randomization, and initial register setup inference.
- Important symbols: `SnippetGenerator::generateConfigurations()`, `computeRegisterInitialValues()`, `generateSelfAliasingCodeTemplates()`, `generateUnconstrainedCodeTemplates()`, `randomGenerator()`, `randomizeUnsetVariables()`, and `validateGeneratedInstruction()`.
- Dependencies: relies on `LLVMState`, `InstructionTemplate`, `CodeTemplate`, `RegisterAliasing`, `ExegesisTarget`, and LLVM MC operand/type metadata.
- Integration role: base implementation used by target-specific serial/parallel generators; it converts abstract templates into concrete `BenchmarkCode` objects and enforces scratch-memory constraints for memory ops.
- Risks: randomness is process-global and only weakly testable; immediate randomization is mostly stubbed to constant `1`; target-specific operand handling is delegated and becomes a hard error if unsupported.
- Study notes: `computeRegisterInitialValues()` is intentionally conservative, zero-initializing first uses of registers that were never defined earlier in the snippet.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/SnippetGenerator.h`
- Purpose: declares the abstract snippet-generation API and shared helpers.
- Important symbols: `SnippetGenerator`, nested `Options { MaxConfigsPerOpcode }`, `SnippetGeneratorFailure`, and free helpers like `randomBit`, `getFirstCommonBit`, `setRandomAliasing`, `randomizeUnsetVariables`, `validateGeneratedInstruction`.
- Dependencies: depends on benchmark/code-template abstractions plus LLVM MC and error types.
- Integration role: central extension point for benchmark modes and targets; subclasses implement `generateCodeTemplates()`.
- Study notes: the split between template generation and configuration expansion is deliberate: subclasses decide dependency structure, base class handles materialization into `BenchmarkCode`.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/SnippetRepetitor.cpp`
- Purpose: implements repetition strategies that expand a snippet into enough dynamic instructions for measurement.
- Important symbols: `DuplicateSnippetRepetitor` duplicates instructions inline; `LoopSnippetRepetitor` builds a machine loop with a loop counter, optional unrolling, loop-block alignment, and liveness propagation; `SnippetRepetitor::Create()` selects by `Benchmark::RepetitionModeE`.
- Dependencies: uses `FunctionFiller`, `ExegesisTarget` loop helpers, `MachineBasicBlock`, `TargetLowering`, and branch probabilities.
- Integration role: benchmark runner asks a repetitor to build the measured function body; loop mode reserves aliasing registers of the loop counter, which feeds back into snippet generation.
- Risks: loop mode bails out to a trivial return if any snippet instruction is a terminator, so some requested repetition modes silently degrade; correctness depends on target-provided `setRegTo()` and `decrementLoopCounterAndJump()`.
- Study notes: `LoopBodySize` can force intra-loop duplication before the backedge, separate from overall `MinInstructions`.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/SnippetRepetitor.h`
- Purpose: declares the repetition abstraction used to fill benchmark functions.
- Important symbols: factory `Create`, virtual `getReservedRegs()`, and virtual `Repeat(...) -> FillFunction`.
- Dependencies: couples `BenchmarkResult` repetition modes, `Assembler.h` filler types, LLVM MC instruction types, and `LLVMState`.
- Integration role: isolates measurement-shape policy from snippet generation and execution.
- Study notes: constructor only stores `State`; all behavior is via subclasses created by the factory.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/SubprocessMemory.cpp`
- Purpose: Linux-only shared-memory support for subprocess benchmarking with annotated memory definitions and auxiliary control memory.
- Important symbols: `getCurrentTID()`, `initializeSubprocessMemory()`, `addMemoryDefinition()`, `setupAuxiliaryMemoryInSubprocess()`, destructor unlinking all recorded SHM names.
- Dependencies: uses POSIX shared memory (`shm_open`, `ftruncate`, `mmap`, `munmap`, `shm_unlink`), exegesis `MemoryValue`, and Linux syscall/TID details.
- Integration role: supports snippet annotations like `MEM-DEF`/`MEM-MAP` by creating parent-owned shared memory and passing file descriptors to the subprocess through an auxiliary page.
- Risks: only compiled for Linux, with Android excluded from the full implementation; `mmap` result checking in `setupAuxiliaryMemoryInSubprocess()` compares casted pointer to `-1` instead of `MAP_FAILED`; memory-definition filling assumes raw APInt storage layout is acceptable bytewise.
- Study notes: naming includes PID/TID to avoid collisions during parallel test runs, especially under `llvm-lit`.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/SubprocessMemory.h`
- Purpose: declares the shared-memory helper object.
- Important symbols: `AuxiliaryMemoryOffset = 1`, `AuxiliaryMemorySize = 4096`, memory-setup methods, and RAII destructor.
- Dependencies: depends on `BenchmarkResult.h` for `MemoryValue`, plus platform `pid_t` handling.
- Integration role: API consumed by subprocess execution paths and target-specific memory-setup code.
- Study notes: comments document the protocol: auxiliary memory slot 0 stores the perf counter FD, later slots store memory-definition FDs.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Target.cpp`
- Purpose: implements target registry, generic target defaults, perf-counter selection, and default generator/runner factories.
- Important symbols: global `cl::OptionCategory` objects, `ExegesisTarget::lookup/registerTarget`, `getIgnoredOpcodeReasonOrNull`, `createCounter`, `createSnippetGenerator`, `createBenchmarkRunner`, `getPfmCounters`, and `getDefault`.
- Dependencies: depends on benchmark runners, snippet generators, `PerfHelper`, and LLVM target/triple utilities.
- Integration role: hub layer between `LLVMState` and concrete architecture backends; it decides which generator/runner to instantiate for each benchmark mode.
- Risks: unsupported or missing perf-counter definitions become hard user-facing errors in measure phase; registry is explicitly not thread-safe.
- Study notes: `PfmCountersInfo::Default` and `Dummy` are constexpr-like static PODs, and lookup uses a sorted CPU table with optional empty-string default entry.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Target.h`
- Purpose: defines the main `ExegesisTarget` architecture interface.
- Important symbols: `PfmCountersInfo`, `CpuAndPfmCounters`, and the large virtual API for register setup, memory/syscall harness generation, snippet generation, runner creation, opcode availability, and state preservation.
- Dependencies: spans benchmark abstractions, perf helpers, validation events, LLVM codegen/MC/IR support, and target parser types.
- Integration role: this is the core portability seam for llvm-exegesis; generic code depends on it for everything architecture-sensitive.
- Risks: many methods default to `report_fatal_error`/`llvm_unreachable`, so partial target implementations fail hard if invoked; some APIs are only meaningful for subprocess memory benchmarking.
- Study notes: the class separates public high-level factory methods from private overridable serial/parallel runner/generator hooks.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/TargetSelect.h`
- Purpose: declares/defines bulk initialization of compiled-in exegesis targets.
- Important symbols: per-target `Initialize${TargetName}ExegesisTarget()` declarations and inline `InitializeAllExegesisTargets()`.
- Dependencies: generated from `llvm/Config/TargetExegesis.def`.
- Integration role: used by the driver before creating `LLVMState` so the registry can resolve the host/selected triple.
- Study notes: this mirrors LLVM’s broader target-init pattern but for exegesis-specific backends.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/UopsBenchmarkRunner.cpp`
- Purpose: implements measurement collection for uop decomposition.
- Important symbols: `UopsBenchmarkRunner::runMeasurements()` reads target `PfmCountersInfo`, collects validation counters, samples each issue counter, then optionally samples `UopsCounter`, producing `BenchmarkMeasure` entries.
- Dependencies: relies on `FunctionExecutor::runAndSample`, target pfm metadata, and validation-counter plumbing from `BenchmarkRunner`.
- Integration role: concrete measurement backend selected by `ExegesisTarget` for `Benchmark::Uops`.
- Risks: result shape depends entirely on target-provided counter tables; missing counter names are skipped silently for issue counters but may make the benchmark mode unavailable earlier.
- Study notes: validation counter values are attached per measure as a `std::map<ValidationEvent, int64_t>`.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/UopsBenchmarkRunner.h`
- Purpose: declares the uops-specific benchmark runner.
- Important symbols: constructor fixing benchmark mode to `Benchmark::Uops`, `kMinNumDifferentAddresses = 6`, and override of `runMeasurements`.
- Dependencies: derives from `BenchmarkRunner`, includes `Target.h`.
- Integration role: instantiated by `ExegesisTarget::createUopsBenchmarkRunner`.
- Study notes: the constant hints at memory-address diversity requirements elsewhere in the runner stack, though not used in this file.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/ValidationEvent.cpp`
- Purpose: implements name/description lookup and parsing for validation events.
- Important symbols: internal `ValidationEventInfos[]`, `getValidationEventName`, `getValidationEventDescription`, `getValidationEventByName`.
- Dependencies: uses LLVM `Expected`, `StringError`, and `errc`.
- Integration role: backs command-line parsing and measurement metadata for concurrent validation counters.
- Risks: enum-to-array indexing is positional; the `static_assert` catches count drift but not semantic reordering mistakes.
- Study notes: supported events are intentionally generic names like `instructions-retired` and cache/TLB miss counters, with target mapping deferred elsewhere.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/ValidationEvent.h`
- Purpose: declares the validation-event enum and CLI option adapter.
- Important symbols: `enum ValidationEvent`, lookup helpers, and `ValidationEventOptions::apply()` which injects literal options into LLVM command-line parsers.
- Dependencies: LLVM `StringRef` and `Error`.
- Integration role: used by `llvm-exegesis.cpp` to define `--validation-counter`.
- Study notes: mapping from enum to actual perf events is not here; comments point to target TableGen/TableDef data.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/X86/CMakeLists.txt`
- Purpose: builds the X86 exegesis support library as `LLVMExegesisX86`.
- Important configuration: adds X86 source/binary include dirs, links `CodeGen`, `MC`, `Support`, `TargetParser`, `X86`, and `Exegesis`, and compiles `Target.cpp` plus `X86Counter.cpp`.
- Dependencies: generated tables `intrinsics_gen` and `X86CommonTableGen`.
- Integration role: packages the X86 backend that `InitializeX86ExegesisTarget()` registers.
- Study notes: the library is static and explicitly disables linking against `LLVM_DYLIB`.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/X86/Target.cpp`
- Purpose: full X86 specialization of `ExegesisTarget`, including opcode filtering, serial/parallel snippet generation tweaks, register constant loading, Linux subprocess-memory/syscall harness generation, and optional LBR counter support.
- Important symbols: `isInvalidMemoryInstr`, `isInvalidOpcode`, `generateLEATemplatesCommon`, `X86SerialSnippetGenerator`, `X86ParallelSnippetGenerator`, `ConstantInliner`, `X86SavedState`, and `ExegesisX86Target` with many overrides (`setRegTo`, `fillMemoryOperands`, `generateMemoryInitialSetup`, `configurePerfCounter`, `generateInstructionVariants`, etc.).
- Dependencies: deep dependence on X86 MC opcode/register classes, generated X86 exegesis tables, Linux syscalls/mmap on supported builds, and perf/LBR support when enabled.
- Integration role: this is the architecture backend that makes X86 benchmarking practical, from snippet shape decisions to subprocess address-space manipulation and CPU-state save/restore.
- Risks: many capabilities are Linux/x86_64-only; unsupported register classes return empty init sequences from `setRegTo`; opcode screening is conservative and string/opcode-form based, so coverage gaps are easy; subprocess harness code assumes page-size/address-space semantics and raw syscalls.
- Study notes: LEA is treated specially in both serial and parallel modes; x87 handling diverges by benchmark mode; optional `x86-disable-upper-sse-registers` deliberately trades search space for frontend simplicity.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/X86/X86Counter.cpp`
- Purpose: implements an LBR-based perf counter for X86 throughput/latency sampling when libpfm and Linux support are available.
- Important symbols: `X86LbrPerfEvent`, `X86LbrCounter`, helper functions `pollLbrPerfEvent`, `copyDataBuffer`, `parseDataBuffer`, `checkLbrSupport`, `readOrError`, `doReadCounter`.
- Dependencies: Linux `perf_event` mmap protocol, libpfm/perfmon headers, LLVM endian utilities, and `pfm::CounterGroup`.
- Integration role: selected by the X86 target when `--x86-lbr-sample-period` is requested, replacing normal counter creation.
- Risks: hardcoded event config is Skylake-specific per comment; parser assumes sample format/layout; `Page.data_tail` is read but not written back, so ownership semantics depend on how the perf ring is used.
- Study notes: the counter filters branch samples to entries whose `from/to` fall within the measured function’s byte range.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/X86/X86Counter.h`
- Purpose: declares the X86 LBR perf-event wrappers behind Linux/libpfm feature guards.
- Important symbols: `X86LbrPerfEvent`, `X86LbrCounter`, `checkLbrSupport()`, `start()`, `readOrError()`.
- Dependencies: `PerfHelper.h`, LLVM `Error`, and compile-time Linux/libpfm macros.
- Integration role: header consumed by the X86 target backend.
- Study notes: entire API disappears when the feature macros are absent, so callers must stay behind matching compile-time guards.

## `sources/llvm-project/llvm/tools/llvm-exegesis/llvm-exegesis.cpp`
- Purpose: main CLI driver for benchmark generation/execution and analysis modes.
- Important symbols/configuration: extensive `cl::opt`/`cl::list` definitions for opcode selection, repetition/aggregation modes, snippet files, subprocess execution, validation counters, analysis clustering, CPU binding, dump options, and perf-counter behavior; core flows are `benchmarkMain()`, `analysisMain()`, `getOpcodesOrDie()`, `generateSnippets()`, and `runBenchmarkConfigurations()`.
- Dependencies: almost every exegesis subsystem, LLVM MC/target init, YAML benchmark I/O, clustering/analysis, and optionally libpfm.
- Integration role: orchestrates target initialization, `LLVMState` creation, snippet generation or parsing, repetitor selection, benchmark execution, result aggregation, and post-hoc analysis.
- Risks: many option combinations are mutually constrained and validated late; subprocess mode rejects dummy counters; snippet-file path supports memory annotations only in subprocess mode; `pfm::pfmTerminate()` is called unconditionally at the end of `benchmarkMain()`.
- Study notes: opcode selection is exclusive among `--opcode-index`, `--opcode-name`, and `--snippets-file`; `AggregateMin` runs both duplicate and loop repetition modes and aggregates afterward.

## `sources/llvm-project/llvm/tools/llvm-extract/CMakeLists.txt`
- Purpose: build script for the `llvm-extract` tool.
- Important configuration: links `Analysis`, `BitWriter`, `Core`, `IPO`, `IRReader`, `IRPrinter`, `Passes`, and `Support`; builds a single-tool executable from `llvm-extract.cpp`.
- Dependencies: generated `intrinsics_gen`.
- Integration role: defines the standalone extraction utility in the LLVM tools tree.
- Study notes: linkage emphasizes IPO and pass pipeline support rather than MC/codegen components.

## `sources/llvm-project/llvm/tools/llvm-extract/llvm-extract.cpp`
- Purpose: CLI utility that keeps or deletes selected globals/functions/basic blocks from an LLVM IR module and writes the reduced module.
- Important symbols/configuration: command-line options for named/regex-based extraction of functions, aliases, globals, and basic blocks; `Recursive` recursively includes callees; modern pass-manager setup repeatedly constructs `PassBuilder`/analysis managers to run `ExtractGVPass`, `BlockExtractorPass`, `GlobalDCEPass`, and strip passes.
- Dependencies: LLVM IR reader, IPO transforms, regex, tool-output support, and bitcode/assembly writers.
- Integration role: debugging/IR-reduction utility for isolating interesting parts of a module.
- Risks: invalid regexes print diagnostics but do not immediately exit before continuing the matching loop; the file repeats pass-manager setup boilerplate several times; deletion mode materializes every non-selected global value, which may be costly.
- Study notes: extraction is set-based via `SetVector<GlobalValue *>`, so duplicate requests collapse naturally; basic-block extraction can split one function into multiple extracted functions depending on `--bb` usage.

## `sources/llvm-project/llvm/tools/llvm-gpu-loader/CMakeLists.txt`
- Purpose: build script for `llvm-gpu-loader`.
- Important configuration: links `Option`, `Object`, `BinaryFormat`, `TargetParser`, and `Support`; builds from a single source file.
- Dependencies: generated `intrinsics_gen`.
- Integration role: produces the GPU loader frontend that depends on a dynamically loaded offload runtime rather than static linkage.
- Study notes: link surface is lightweight and object-format oriented.

## `sources/llvm-project/llvm/tools/llvm-gpu-loader/llvm-gpu-loader.cpp`
- Purpose: launches a GPU executable using the dynamically loaded LLVM offload API, emulating a normal process-style entry flow with `_begin`, `_start`, and `_end` kernels.
- Important symbols/configuration: CLI options for thread/block dimensions and target file/args; helper structs `BeginArgs`, `StartArgs`, `EndArgs`; helpers `copyArgumentVector`, `copyEnvironment`, `findDevice`, `getHostDevice`, `launchKernel`; ELF machine detection chooses CUDA vs AMDGPU backend filtering.
- Dependencies: `llvm-gpu-loader.h` offload API, LLVM object/ELF utilities, memory buffers, command-line parsing, and host/device memory copies through the offload runtime.
- Integration role: runtime bridge between a compiled GPU binary and a selected offload platform/device, including argc/argv/envp marshalling and return-code retrieval.
- Risks: assumes specific kernel symbol names exist; memory allocated with `OL_ALLOC_TYPE_HOST` is treated as directly writable from host code; backend detection only handles ELF/CUDA/AMDGPU explicitly and otherwise falls back to runtime device validation.
- Study notes: launch dimensions are minimal for `_begin`/`_end` and user-configured only for `_start`; the tool intentionally resembles a userspace loader more than a compiler utility.

## `sources/llvm-project/llvm/tools/llvm-gpu-loader/llvm-gpu-loader.h`
- Purpose: declares a minimal C ABI shim for the LLVM offload runtime and loads it dynamically from `libLLVMOffload.so`.
- Important symbols: opaque handle typedefs, enum/type definitions mirroring runtime ABI, global function-pointer declarations like `olInit`, `olLaunchKernel`, `olMemcpy`, and `loadLLVMOffload()`.
- Dependencies: LLVM `DynamicLibrary` and `Error`.
- Integration role: decouples `llvm-gpu-loader` from link-time availability of the offload runtime.
- Risks: global function pointers are mutable process-wide state; library name is hardcoded to `libLLVMOffload.so`; symbol resolution failures are fatal to initialization.
- Study notes: the `DYNAMIC_INIT` macro resolves every required symbol eagerly, which keeps later call sites simple.

## `sources/llvm-project/llvm/tools/llvm-gsymutil/CMakeLists.txt`
- Purpose: build script for `llvm-gsymutil`, including option-table generation.
- Important configuration: links debug-info, MC/object, support, target-parser, and all enabled targets; generates `Opts.inc` from `Opts.td` via `-gen-opt-parser-defs`; enables `GENERATE_DRIVER`.
- Dependencies: `GSYMUtilOptsTableGen`.
- Integration role: wires the GSYM utility’s custom option parser and multi-architecture object/debug-info dependencies.
- Study notes: `${LLVM_TARGETS_TO_BUILD}` linkage indicates this tool may need broad target knowledge for object handling.

## `sources/llvm-project/llvm/tools/llvm-gsymutil/Opts.td`
- Purpose: TableGen definition of the `llvm-gsymutil` CLI.
- Important configuration: defines help/version/verbose flags and option families for `--convert`, `--symtab-file`, `--arch`, `--out-file`, `--verify`, `--num-threads`, `--segment-size`, `--address`, `--addresses-from-stdin`, merged-function controls, callsite import, JSON summary output, and hidden `--benchmark-reader`.
- Dependencies: LLVM option TableGen schema via `OptParser.td`.
- Integration role: generates the typed option IDs/string tables used by `llvm-gsymutil.cpp`.
- Study notes: several options are multi-use (`--arch`, `--merged-functions-filter`), and the help strings document important mode constraints that the C++ code enforces.

## `sources/llvm-project/llvm/tools/llvm-gsymutil/llvm-gsymutil.cpp`
- Purpose: implements GSYM file dumping, address lookup, DWARF/object-to-GSYM conversion, verification, merged-function handling, and lookup benchmarking.
- Important symbols: custom `GSYMUtilOptTable`, many global option state variables, `parseArgs()`, object/image-base helpers, `resolveSymtabObject()`, `handleObjectFile()`, `handleBuffer()`, `convertFileToGSYM()`, `doLookup()`, `benchmarkReader()`, and `llvm_gsymutil_main()`.
- Dependencies: LLVM object/DWARF/GSYM libraries, JSON, regex, driver support, and Mach-O universal-binary helpers.
- Integration role: end-user frontend for generating and querying GSYM symbolication databases across ELF and Mach-O inputs.
- Risks: global mutable option state makes reuse awkward; some error paths call helper `error()` that exits immediately, mixing `Expected`-style propagation with process termination; architecture matching logic for symtab sidecars is strict and easy to trip.
- Study notes: conversion path builds a `GsymCreatorV1` or `V2` based on `--output-version`, optionally merges identical-address functions before symbol-table import, and can emit categorized JSON error summaries from `OutputAggregator`.

## `sources/llvm-project/llvm/tools/llvm-ifs/CMakeLists.txt`
- Purpose: build script for `llvm-ifs`, with option-table generation.
- Important configuration: links `BinaryFormat`, `InterfaceStub`, `ObjectYAML`, `Option`, `Support`, `TargetParser`, and `TextAPI`; builds from `ErrorCollector.cpp` and `llvm-ifs.cpp`; enables `GENERATE_DRIVER`.
- Dependencies: `IFSOptsTableGen`.
- Integration role: packages the interface-stub conversion tool and its custom error aggregation utility.
- Study notes: presence of both `InterfaceStub` and `TextAPI` implies format conversion across multiple ABI/interface representations.

## `sources/llvm-project/llvm/tools/llvm-ifs/ErrorCollector.cpp`
- Purpose: implements aggregated error collection with optional fatal-on-destruction semantics.
- Important symbols: `escalateToFatal()`, `addError()`, `makeError()` using `joinErrors`, `log()`, destructor behavior, and `fatalUnhandledError()`.
- Dependencies: LLVM `Error`, `WithColor`, and raw streams.
- Integration role: utility for workflows that want to try multiple operations, accumulate failures, and decide later whether to report or crash.
- Risks: `Tags` and `Errors` must stay index-aligned manually; destructor can abort the process if callers forget to drain errors after escalation.
- Study notes: unlike plain `llvm::Error`, the class intentionally allows non-fatal destruction when configured that way, consuming stored errors automatically.

## `sources/llvm-project/llvm/tools/llvm-ifs/ErrorCollector.h`
- Purpose: declares the `ErrorCollector` helper and documents its ownership/fatality semantics.
- Important symbols: constructor flag `UseFatalErrors`, `makeError()`, `addError()`, `escalateToFatal()`, and private logging/fatal helpers.
- Dependencies: LLVM `Error` and raw streams.
- Integration role: reusable support code for `llvm-ifs`.
- Study notes: copy is disabled; move is intentionally omitted pending a tested use case.

## `sources/llvm-project/llvm/tools/llvm-ifs/Opts.td`
- Purpose: TableGen definition of the `llvm-ifs` command line.
- Important configuration: options cover target/arch metadata, input/output formats and paths, symbol exclusion, IFS target hints/stripping, soname, stripping of undefined/needed/size fields, and `--write-if-changed`.
- Dependencies: LLVM `OptParser.td`.
- Integration role: generates the parser tables used by the tool driver.
- Study notes: several options are marked deprecated in help text (`--output`, `--output-format`), indicating compatibility baggage in the CLI surface.
