## `sources/llvm-project/llvm/tools/llvm-dwarfdump/Coverage.cpp`
- Purpose: computes per-variable source-line coverage from DWARF, optionally against a baseline object, and prints tabular coverage stats for `llvm-dwarfdump --show-variable-coverage`.
- Important symbols: `addLines()` maps address ranges to `(file,line)` pairs from `DWARFDebugLine`; `convertFileIndices()` canonicalizes per-CU file indices across compilations; `computeVariableCoverage()` intersects `DW_AT_location` ranges with parent scope ranges; `computeSubroutineCoverage()` subtracts inlined-subroutine lines from enclosing subroutine lines; `VarKey` identifies variables by linkage names + decl file/line; `showVariableCoverage()` drives baseline/current aggregation.
- Dependencies/integration: tightly coupled to `DWARFDie`, `DWARFContext`, line tables, and LLVM set ops (`set_intersect`, `set_subtract`); called from `llvm-dwarfdump.cpp` after object/context loading.
- Risks/study notes: identity uses linkage names and decl locations, so missing names drop variables entirely; baseline matching is heuristic, not DIE-offset based; parent/inlined traversal is recursive; line coverage depends on line-table fidelity and ignores line `0`; warnings go to `errs()` separately from main table.

## `sources/llvm-project/llvm/tools/llvm-dwarfdump/SectionSizes.cpp`
- Purpose: collects aggregate sizes of DWARF/debug sections and prints a human-readable size table with percentages.
- Important symbols: `calculateSectionSizes()` sums `SectionRef::getSize()` for `Section.isDebugSection()` into `SectionSizes`; `prettyPrintSectionSizes()` computes column widths and renders totals; `collectObjectSectionSizes()` is the public handler.
- Dependencies/integration: depends on `SectionSizes` from `llvm-dwarfdump.h`, `ObjectFile` section iteration, `WithColor` warning handler, and is selected by `--show-section-sizes` in `llvm-dwarfdump.cpp`.
- Risks/study notes: percentages divide by full object size, not only mapped sections; same-name debug sections are merged; archive-wide cumulative reporting is explicitly not implemented.

## `sources/llvm-project/llvm/tools/llvm-dwarfdump/Statistics.cpp`
- Purpose: emits JSON debug-info quality metrics for variables, parameters, functions, call sites, line tables, and section sizes.
- Important symbols: `SaturatingUINT64` prevents wraparound by saturating to `UINT64_MAX`; `PerFunctionStats`, `GlobalStats`, `LocationStats`, `LineStats` hold metric families; `collectStatsRecursive()` walks DIE trees and handles scopes, inline instances, abstract origins, and zero-location coverage; `collectStatsForDie()` computes location/type/source-location counters and byte coverage; `printDatum()` / `printLocationStats()` serialize JSON.
- Dependencies/integration: uses `DWARFContext`, `DWARFExpression`, location lists, line tables, `calculateSectionSizes()`, and LLVM JSON output; exposed through `collectStatsForObjectFile()` and used by `llvm-dwarfdump --statistics`.
- Risks/study notes: abstract-origin handling is complex and split across local/out-of-order/cross-CU passes; overlap counting assumes non-overlapping location entries in practice; JSON schema is versioned (`Version = 9`) and comments note algorithm changes should bump it; metrics are trend-oriented, not absolute truth.

## `sources/llvm-project/llvm/tools/llvm-dwarfdump/fuzzer/CMakeLists.txt`
- Purpose: builds a dedicated libFuzzer target for `llvm-dwarfdump`.
- Important configuration: links `DebugInfoDWARF`, `Object`, `Support`; defines `llvm-dwarfdump-fuzzer` from one source file; `EXCLUDE_FROM_ALL` keeps it out of normal default builds.
- Dependencies/integration: uses LLVM’s `add_llvm_fuzzer` build macro and the DWARF/object stack used by the tool itself.
- Risks/study notes: minimal config, but coverage of parser behavior depends entirely on the fuzz entrypoint implementation.

## `sources/llvm-project/llvm/tools/llvm-dwarfdump/fuzzer/llvm-dwarfdump-fuzzer.cpp`
- Purpose: fuzzes DWARF parsing/dumping by feeding arbitrary bytes into `ObjectFile::createObjectFile()` and `DWARFContext::dump()`.
- Important symbols: `LLVMFuzzerTestOneInput()` copies input into a `MemoryBuffer`, parses it as an object, builds a `DWARFContext`, then dumps all sections with `DIDT_All` to `nulls()`.
- Dependencies/integration: uses `ObjectFile`, `MemoryBuffer`, `DIContext`, and `DWARFContext`; paired with the fuzzer CMake target.
- Risks/study notes: only exercises paths reachable from `DICtx->dump`; invalid objects are silently discarded via `consumeError`; no option matrix or verifier/statistics coverage.

## `sources/llvm-project/llvm/tools/llvm-dwarfdump/llvm-dwarfdump.cpp`
- Purpose: main CLI for DWARF dumping, lookup, verification, source extraction, statistics, section sizes, and variable coverage.
- Important symbols/config: custom `cl::parser` specializations for `OffsetOption`/`BoolOption` support optional `=<offset>` flags; many `cl::opt/list/alias` declarations define the CLI surface; `getDumpOpts()` converts global flags into `DIDumpOptions`; `handleBuffer()/handleArchive()/handleFile()` normalize object/archive/fat-binary input handling; `dumpObjectFile()`, `verifyObjectFile()`, `collectObjectSources()`, `lookup()` implement mode-specific handlers.
- Dependencies/integration: central orchestrator for helpers in `llvm-dwarfdump.h`, `DWARFContext`, `ObjectFile`, `Archive`, Mach-O universal binaries, MC register info, and LLVM command-line/runtime utilities.
- Risks/study notes: heavy global-state option parsing; mode dispatch is mutually exclusive except variable-coverage baseline pass, which runs after main mode; some behaviors are explicitly partial (`lookup` section index TODO, `Diff` vs `Verbose` incompatible); recursive DIE/source scanning can be expensive.

## `sources/llvm-project/llvm/tools/llvm-dwarfdump/llvm-dwarfdump.h`
- Purpose: shared declarations for `llvm-dwarfdump` helper modules.
- Important symbols: `SectionSizes` stores per-debug-section totals plus total object/debug bytes; declares `calculateSectionSizes()`, `collectStatsForObjectFile()`, `collectObjectSectionSizes()`, and `showVariableCoverage()`.
- Dependencies/integration: includes `MapVector`, `StringMap`, `DWARFContext`, `ObjectFile`, `raw_ostream`; consumed by `Coverage.cpp`, `SectionSizes.cpp`, `Statistics.cpp`, and the main tool.
- Risks/study notes: interface is intentionally small; `SectionSizes.DebugSectionSizes` preserves insertion order via `MapVector`, which affects print order.

## `sources/llvm-project/llvm/tools/llvm-dwarfutil/CMakeLists.txt`
- Purpose: builds `llvm-dwarfutil`, including generated option parser tables.
- Important configuration: tablegens `Options.inc` from `Options.td`; defines `DwarfutilTableGen`; links a broad set of DWARF linker, object, option, target, and codegen components; builds from `llvm-dwarfutil.cpp` and `DebugInfoLinker.cpp`.
- Dependencies/integration: this target sits on top of both classic and parallel DWARF linker libraries and LLVM objcopy support.
- Risks/study notes: link component list is large, reflecting a tool that both rewrites objects and links debug info.

## `sources/llvm-project/llvm/tools/llvm-dwarfutil/DebugInfoLinker.cpp`
- Purpose: wraps LLVM DWARF linkers to garbage-collect/rebuild debug info for one object file and stream the result into replacement sections.
- Important symbols: `ObjFileAddressMap` implements `AddressesMap` using tombstone policies plus executable section ranges to decide live/dead addresses; `knownByDWARFUtil()` and `getAcceleratorTableKind()` classify debug sections; `linkDebugInfoImpl<Linker>()` sets up diagnostics, streamer/emitter, `DWARFContext`, `DWARFFile`, target DWARF version, accelerator tables, unknown-section warnings, and executes `link()`.
- Dependencies/integration: depends on classic and parallel `DWARFLinker`, `DwarfStreamer`, `DWARFContext`, `ObjectFile`, and local `Options`/`Error`; called from `llvm-dwarfutil.cpp`.
- Risks/study notes: dead-address detection is policy-sensitive and partly heuristic (`exec` checks text-section containment); warning/error logging uses `try_lock()` and can drop messages under contention; only a subset of debug sections is recognized; unknown debug sections are skipped, not preserved.

## `sources/llvm-project/llvm/tools/llvm-dwarfutil/DebugInfoLinker.h`
- Purpose: public interface for debug-info relinking in `llvm-dwarfutil`.
- Important symbols: `isDebugSection()` treats `.debug*`, `.zdebug*`, and `.gdb_index` as debug sections; `linkDebugInfo()` is the main entrypoint.
- Dependencies/integration: referenced by `llvm-dwarfutil.cpp` and implemented in `DebugInfoLinker.cpp`.
- Risks/study notes: section classification is name-based, so nonstandard naming falls out of scope.

## `sources/llvm-project/llvm/tools/llvm-dwarfutil/Error.h`
- Purpose: local error/warning/verbose helpers for `llvm-dwarfutil`.
- Important symbols: `error()` drains an LLVM `Error`, prints colored messages, then exits; `warning()` prints to `errs()`; `verbose()` prints to `outs()` only when enabled.
- Dependencies/integration: thin wrapper over LLVM `Error`, `WithColor`, and streams; used throughout dwarfutil sources.
- Risks/study notes: `error()` is process-terminating, so callers cannot recover; output channel split (`errs` vs `outs`) matters for scripting.

## `sources/llvm-project/llvm/tools/llvm-dwarfutil/Options.h`
- Purpose: defines the normalized runtime options struct and enums for `llvm-dwarfutil`.
- Important symbols: `TombstoneKind`, `DwarfUtilAccelKind`, and `Options` fields controlling GC, ODR dedup, separate debug file emission, threading, verification, linker choice, and accelerator rebuilds; `getSeparateDebugFileName()` appends `.debug`.
- Dependencies/integration: parsed in `llvm-dwarfutil.cpp`, consumed by `DebugInfoLinker.cpp`.
- Risks/study notes: output naming policy is fixed to `OutputFileName + ".debug"`; defaults favor GC enabled, ODR dedup enabled, and no accelerator rebuild.

## `sources/llvm-project/llvm/tools/llvm-dwarfutil/Options.td`
- Purpose: declarative option-table source for `llvm-dwarfutil`.
- Important configuration: `BB` multiclass generates paired `--foo` / `--no-foo` flags; defines `build-accelerator`, `linker`, `odr-deduplication`, `garbage-collection`, `separate-debug-file`, `tombstone`, `num-threads`/`-j`, `verbose`, `verify`, `version`, `help`.
- Dependencies/integration: tablegen produces `Options.inc`, which drives parsing in `llvm-dwarfutil.cpp`.
- Risks/study notes: help text documents semantic defaults and accepted enumerants; parser logic must stay aligned with these strings manually.

## `sources/llvm-project/llvm/tools/llvm-dwarfutil/llvm-dwarfutil.cpp`
- Purpose: CLI frontend that parses options, optionally links/rebuilds debug sections, rewrites output object(s), splits debug info, preserves permissions, and verifies results.
- Important symbols: generated option-table bootstrapping; `validateAndSetOptions()` normalizes CLI into `Options` and enforces constraints; `raw_crc_ostream` computes GNU debuglink CRC while writing; `saveSeparateDebugInfo()`, `saveNonDebugInfo()`, `saveLinkedDebugInfo()`, `saveCopyOfFile()` implement output modes; `applyCLOptions()` chooses between relinking, splitting, or copying; `verifyOutput()` runs DWARF verifier on the produced file.
- Dependencies/integration: uses `DebugInfoLinker`, LLVM objcopy APIs, `FilePermissionsApplier`, `DWARFContext`, and generated `Options.inc`.
- Risks/study notes: `addSectionsFromLinkedData()` only supports ELF flavors explicitly listed; many flows reconstruct output by stripping old debug sections and reinserting rebuilt ones; verbose mode forces single-threaded execution.

## `sources/llvm-project/llvm/tools/llvm-dwp/CMakeLists.txt`
- Purpose: builds the `llvm-dwp` split-DWARF package merger and its generated option parser.
- Important configuration: links `DebugInfoDWARF`, `DWP`, `Object`, `Option`, `Support`; tablegens `Opts.inc`; uses `GENERATE_DRIVER`; optionally installs `dwp` symlink.
- Dependencies/integration: depends on LLVM’s DWP library and opt-table generation.
- Risks/study notes: build is straightforward; most behavior lives in the single `llvm-dwp.cpp` source and the `DWP` library.

## `sources/llvm-project/llvm/tools/llvm-dwp/Opts.td`
- Purpose: declarative command-line spec for `llvm-dwp`.
- Important configuration: defines `-e` executable inputs, `-o` output, overflow behavior (`--continue-on-cu-index-overflow[=continue|soft-stop]`), DWARF64 string-offset promotion modes, and `--prioritize-discard-path`.
- Dependencies/integration: tablegen emits `Opts.inc`, used by `llvm-dwp.cpp`.
- Risks/study notes: string-valued joined options must match parser branches exactly; help text encodes policy choices around truncation and DWARF64 promotion.

## `sources/llvm-project/llvm/tools/llvm-dwp/llvm-dwp.cpp`
- Purpose: CLI that gathers `.dwo` paths from direct inputs and/or executable DWARF references, then writes a `.dwp` package.
- Important symbols: `getDWOFilenames()` walks compile units, reading `DW_AT_dwo_name` and `DW_AT_comp_dir`; `llvm_dwp_main()` parses options, resolves overflow/promotion policies, optionally reorders DWO files in soft-stop mode with `--prioritize-discard-path`, and invokes `write()` on `DWPWriter`.
- Dependencies/integration: uses LLVM `DWP` library types (`DWPWriter`, `OnCuIndexOverflow`, `Dwarf64StrOffsetsPromotion`), `DWARFContext`, `ObjectFile`, filesystem helpers, and generated option tables.
- Risks/study notes: global statics hold parsed options; canonical-path logic for discard prioritization silently ignores invalid real paths with a warning; absent DWO references in executables are treated as a warning + success exit.

## `sources/llvm-project/llvm/tools/llvm-exegesis/CMakeLists.txt`
- Purpose: builds the `llvm-exegesis` tool and links per-target exegesis backends.
- Important configuration: adds `lib/` first to define `LLVM_EXEGESIS_TARGETS`; appends each enabled target’s asm parser/codegen/desc/disassembler/info components; builds `llvm-exegesis.cpp`; links `LLVMExegesis` plus `LLVMExegesis${target}` static libs.
- Dependencies/integration: target list is data-driven from the subdirectory; tool is built with dylib linking disabled.
- Risks/study notes: supported targets are compile-time dependent; link surface grows with enabled targets.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/AArch64/CMakeLists.txt`
- Purpose: builds the AArch64-specific exegesis backend library.
- Important configuration: includes source/binary target directories for generated AArch64 headers; links `AArch64`, `Exegesis`, `MC`, `CodeGen`, `Core`, `Support`; builds static `LLVMExegesisAArch64` from `Target.cpp`; depends on `AArch64CommonTableGen`.
- Dependencies/integration: provides the AArch64 implementation registered into the generic exegesis framework.
- Risks/study notes: relies on generated target files and in-tree AArch64 backend internals.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/AArch64/Target.cpp`
- Purpose: AArch64 target adapter for llvm-exegesis, handling register initialization, loop generation, target passes, architecture matching, and some operand randomization.
- Important symbols: many `load*Immediate` helpers synthesize `MCInst` sequences for GPR/FPR/predicate/system/pair/vector register classes; `ExegesisAArch64Target` overrides `setRegTo()`, `getDefaultLoopCounterRegister()`, `decrementLoopCounterAndJump()`, `getUnavailableRegisters()`, `matchesArch()`, `addTargetSpecificPasses()`, and `randomizeTargetMCOperand()`.
- Dependencies/integration: depends on AArch64 opcode/register definitions, generated `AArch64GenExegesis.inc`, and the generic `ExegesisTarget` framework; registered by `InitializeAArch64ExegesisTarget()`.
- Risks/study notes: several register classes are still TODO; many initializers assume zero or narrow immediates; operand randomization explicitly contains a “hacky fix” for unknown operands and warns that system instructions need opcode-specific handling for correctness.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Analysis.cpp`
- Purpose: renders exegesis benchmark clustering results as CSV or HTML and compares measured clusters against LLVM scheduling-model expectations.
- Important symbols: escaping helpers for CSV/HTML; `writeSnippet()` disassembles encoded snippets via `DisassemblerHelper`; `printInstructionRowCsv()` emits cluster rows; `makePointsPerSchedClass()` groups benchmarks by resolved sched class; `SchedClassCluster::measurementsMatch()` compares cluster centroids to `ResolvedSchedClass`; HTML printers render cluster tables, sched-class metadata, and raw noise clusters.
- Dependencies/integration: uses `BenchmarkResult`, `Clustering`, `SchedClassResolution`, `LLVMState`, `MCSubtargetInfo`, and disassembly helpers; implements `Analysis::run<PrintClusters>` and `run<PrintSchedClassInconsistencies>`.
- Risks/study notes: sched-class grouping uses only the key instruction’s class, not full snippets; HTML output is hand-built and not templated; empty/undecodable snippets degrade into explicit error markers.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Analysis.h`
- Purpose: declares the `Analysis` helper that post-processes benchmark clustering output.
- Important symbols: public pass tags `PrintClusters` and `PrintSchedClassInconsistencies`; nested `SchedClassCluster` and `ResolvedSchedClassAndPoints`; helpers for CSV/HTML printing and snippet rendering.
- Dependencies/integration: depends on clustering, disassembly, sched-class resolution, MC instruction metadata, and LLVM error/stream APIs.
- Risks/study notes: template `run()` specializations live in the `.cpp`; header exposes enough structure for analysis pipelines without embedding implementation details.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Assembler.cpp`
- Purpose: builds executable benchmark snippets by constructing a temporary `MachineFunction`, filling setup/measurement code, running codegen passes, emitting an object, and optionally JIT-loading it.
- Important symbols: `generateSnippetSetupCode()` loads register and memory setup based on `BenchmarkKey`; `BasicBlockFiller`/`FunctionFiller` translate `MCInst` into `MachineInstr`; `assembleToStream()` creates module/MF state, applies target-specific and mandatory passes (`postrapseudos`, `prologepilog`), and emits an object file; `ExecutableFunction::create()` loads the object into ORC JIT and exposes callable bytes; `getBenchmarkFunctionBytes()` extracts the single benchmark function body from an object.
- Dependencies/integration: deep integration with LLVM codegen, GlobalISel, pass manager, ORC JIT, object parsing, target-specific `ExegesisTarget`, and optional Linux/perf support.
- Risks/study notes: assumes a single generated function named `foo` with predictable layout; memory-setup flow depends on platform features and live-ins; disabling liveness tracking when setup is incomplete trades correctness for progress.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Assembler.h`
- Purpose: public declarations for snippet assembly/JIT support in llvm-exegesis.
- Important symbols: `getFunctionReservedRegs()`, `BasicBlockFiller`, `FunctionFiller`, `FillFunction`, `assembleToStream()`, object helpers, `ExecutableFunction`, `getBenchmarkFunctionBytes()`, and `createVoidVoidPtrMachineFunction()`.
- Dependencies/integration: used by benchmark generation/execution code; exposes machine-function level construction utilities to the rest of exegesis.
- Risks/study notes: `assembleToStream()` signature includes benchmark-key/memory-setup knobs, so callers must supply consistent live-ins and initialization state.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/BenchmarkCode.h`
- Purpose: lightweight container for code snippets scheduled for benchmarking.
- Important symbols: `BenchmarkCode` bundles `BenchmarkKey`, `LiveIns`, and free-form `Info`.
- Dependencies/integration: depends on `BenchmarkResult.h` for `BenchmarkKey` and uses MC register types; likely passed between snippet generators and runners.
- Risks/study notes: intentionally simple transport type; correctness depends on `LiveIns` matching generated code requirements.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/BenchmarkResult.cpp`
- Purpose: serializes/deserializes exegesis benchmark results and related MC-level structures to/from YAML.
- Important symbols: internal `YamlContext` maps opcode/register names to numeric forms and serializes `MCInst`/`MCOperand`; YAML traits cover `MCInst`, `BenchmarkMeasure`, validation-counter maps, `RegisterValue`, `BenchmarkKey`, `Benchmark`, and `TripleAndCpu`; `Benchmark::readYaml(s)`, `writeYamlTo()`, `readTriplesAndCpusFromYamls()` implement the API; `PerInstructionStats::push()` aggregates measurements.
- Dependencies/integration: depends on `LLVMState`, object YAML, validation events, and benchmark types; central to file interchange for llvm-exegesis.
- Risks/study notes: YAML decoding accumulates textual errors in `YamlContext`; operand support only covers regs, integer immediates, and DFP immediates, with everything else serialized as `INVALID`; backward-compatibility shims exist for `debug_string` and `num_repetitions`.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/BenchmarkResult.h`
- Purpose: core data-model header for benchmark inputs/results, memory/register initialization, and measurement statistics.
- Important symbols: `BenchmarkPhaseSelectorE`, `BenchmarkFilter`; `MemoryValue`, `MemoryMapping`; `BenchmarkKey` with instructions, register initial values, memory setup, config, snippet address, loop register; `BenchmarkMeasure`; `Benchmark` with mode, CPU/triple metadata, measurement vector, assembled bytes, and YAML read/write APIs; `PerInstructionStats`.
- Dependencies/integration: foundational header used across exegesis assembly, execution, analysis, and YAML serialization.
- Risks/study notes: `Benchmark` is movable but non-copyable; some enums are multi-purpose workflow controls, so callers need consistent interpretation; measurement semantics distinguish per-instruction, per-snippet, and raw values.
