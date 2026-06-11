## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/BenchmarkRunner.cpp`
- Purpose: implements the core benchmark execution pipeline: assemble snippet text, optionally dump/disassemble it, choose an execution backend, run measurements, and normalize results per instruction/per repeated snippet.
- Important symbols:
  - `BenchmarkRunner::FunctionExecutor::runAndSample()` splits composite counters like `P23+P24`, runs each counter, and sums values.
  - `InProcessFunctionExecutorImpl` executes JITted code in-process with `CrashRecoveryContext`, `ScratchSpace`, and target-created `pfm::CounterGroup`.
  - `SubProcessFunctionExecutorImpl` is Linux-only isolation for snippet execution; it uses `fork`, `ptrace`, `socketpair`, `mmap`, CPU affinity, and `SubprocessMemory`.
  - `printAssembledSnippet()` extracts benchmark function bytes, disassembles them with `DisassemblerHelper`, and prints debug previews under LLVM debug channels.
  - `getRunnableConfiguration()` gates work by `BenchmarkPhaseSelector`, captures `BenchmarkResult`, assembles both preview and real snippet variants, and stores the object file.
  - `runConfiguration()` optionally writes the object file, skips measurement for dry phases, executes measurements, then scales raw values into per-instruction and per-snippet metrics.
- Dependencies: `Assembler`, `Target`, `PerfHelper`, `SubprocessMemory`, `DisassemblerHelper`, LLVM object/JIT support, Linux `ptrace`/`mmap`/`rseq` APIs for subprocess mode.
- Integration role: this is the central bridge between snippet generation and concrete measurement runners like latency/uops runners.
- Risks:
  - Subprocess mode is Linux-specific and full of ABI/runtime assumptions: `ptrace`, `SYS_getcpu`, `SYS_rseq`, page alignment, signal semantics.
  - `MAP_FIXED_NOREPLACE` fallback behavior comes from `MmapUtils.h`; on old kernels this may clobber mappings.
  - Validation counter vectors are assumed pre-sized and ordered consistently with target metadata.
  - Debug disassembly relies on successful extraction/decoding of the benchmark function bytes; decode failure truncates output.
- Study notes: trace the call chain `getRunnableConfiguration() -> createFunctionExecutor() -> runMeasurements()` to understand where backend-independent setup ends and metric-specific logic begins.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/BenchmarkRunner.h`
- Purpose: declares the abstract benchmark runner API shared by latency/uops-style runners.
- Important symbols:
  - `ExecutionModeE { InProcess, SubProcess }` selects JIT execution backend.
  - `RunnableConfiguration` packages `BenchmarkResult` plus assembled `ObjectFile`.
  - `ScratchSpace` provides 1 MiB aligned memory for snippets touching memory.
  - `FunctionExecutor` abstracts “run snippet while sampling counters”.
  - Pure virtual `runMeasurements()` is the metric-specific extension point.
- Dependencies: `Assembler`, `BenchmarkCode`, `BenchmarkResult`, `LlvmState`, `SnippetRepetitor`, LLVM object/error types.
- Integration role: subclasses fill in only measurement aggregation logic while this base owns assembly/execution orchestration.
- Risks: move-only `RunnableConfiguration` intentionally prevents casual copying; callers must respect one-shot ownership semantics.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/CMakeLists.txt`
- Purpose: build definition for the `LLVMExegesis` static library and target-specific subdirectories.
- Important configuration:
  - Enables per-target subdirs only if `LLVM_TARGETS_TO_BUILD` contains `X86`, `AArch64`, `PowerPC`, `Mips`, `RISCV`.
  - Links major LLVM codegen/MC/JIT/object components plus optional `pfm` and `rt`.
  - Builds `LLVMExegesis` as `STATIC` and disables linking against `LLVM_DYLIB`.
- Dependencies: optional `LLVM_ENABLE_LIBPFM` + `HAVE_LIBPFM`; optional `HAVE_LIBRT`.
- Integration role: this is the library aggregation point; anything omitted here is invisible to the exegesis library.
- Risks: feature availability is compile-time gated, so runtime behavior differs materially by platform/build flags.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Clustering.cpp`
- Purpose: clusters benchmark measurements, either by data similarity (`DBSCAN`) or by resolved sched class (`Naive`).
- Important symbols:
  - `rangeQuery()` and `clusterizeDbScan()` implement a simple DBSCAN.
  - `validateAndSetup()` rejects inconsistent measurement dimensionality/keys and separates errored benchmarks.
  - `clusterizeNaive()` groups by opcode + resolved sched class from `ResolvedSchedClass`.
  - `stabilize()` forces all benchmarks sharing opcode+config into a new unstable cluster if DBSCAN split them across clusters.
  - `SchedClassClusterCentroid` accumulates `PerInstructionStats` and validates measurement shapes by benchmark mode.
- Dependencies: `BenchmarkResult`, `SchedClassResolution`, LLVM containers/algorithms.
- Integration role: feeds analysis workflows that compare measured clusters against scheduling-model expectations.
- Risks:
  - DBSCAN is intentionally inefficient O(N^2)-ish and suited only to the documented small problem size.
  - Error points are treated specially and can silently bypass neighborhood checks.
  - Naive clustering assumes sched class resolution is meaningful for the target.
- Study notes: stabilization is important; raw DBSCAN clusters are post-processed to restore opcode/config coherence.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Clustering.h`
- Purpose: public clustering data model and factory.
- Important symbols:
  - `BenchmarkClustering::create()` chooses `Dbscan` vs `Naive`.
  - `ClusterId` bit-packs valid/noise/error/undef states plus “unstable” status.
  - `Cluster` stores point indices only; the original `Benchmark` data stays external in `Points_`.
  - `isNeighbour()` computes squared Euclidean distance over `PerInstructionValue`.
  - `SchedClassClusterCentroid` exposes aggregate stats and validation.
- Dependencies: `BenchmarkResult`, LLVM error support.
- Integration role: analysis clients use this as the canonical clustering representation.
- Risks: `Cluster::PointIndices` is `std::vector<int>` while many internal APIs use `size_t`; large-index mismatch is theoretically possible.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/CodeTemplate.cpp`
- Purpose: implements lightweight code-template utilities used by snippet generators.
- Important symbols:
  - `InstructionTemplate` wraps an `Instruction` plus per-variable `MCOperand` assignments.
  - `build()` materializes an `MCInst` using explicit operands only.
  - `ExecutionMode` helpers (`isEnumValue`, `getName`, `getAllExecutionBits`, `getExecutionModeBits`) support bitmask-style classification of serialization/parallelization strategies.
- Dependencies: `MCInstrDescView`, LLVM bitmask helpers.
- Integration role: this is the representation snippet generators mutate before assembly.
- Risks: `build()` assumes all required variable values are already populated; there is no runtime validation.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/CodeTemplate.h`
- Purpose: declares instruction and snippet template structures plus execution-mode taxonomy.
- Important symbols:
  - `InstructionTemplate` exposes `getValueFor()` by `Variable` or `Operand`.
  - `ExecutionMode` enumerates why an instruction is serial/parallel and is used as a bitmask.
  - `CodeTemplate` holds execution classification, config/info strings, instruction list, and optional scratch-memory register.
- Dependencies: `MCInstrDescView`, LLVM `BitmaskEnum`.
- Integration role: shared contract between instruction analysis and snippet generation.
- Study notes: `CodeTemplate::Config` is user-visible metadata later carried into `BenchmarkKey`.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/DisassemblerHelper.cpp`
- Purpose: constructs target-specific LLVM MC disassembler/printer objects.
- Important symbols: constructor initializes `MCAsmInfo`, `MCInstPrinter`, `MCContext`, and `MCDisassembler` from `LLVMState`.
- Dependencies: `LLVMState`, `TargetRegistry`.
- Integration role: supports debug disassembly of assembled snippets.
- Risks: hard-asserts if target disassembler support was not initialized.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/DisassemblerHelper.h`
- Purpose: small helper wrapper for decoding bytes into `MCInst` and printing assembly text.
- Important symbols:
  - `printInst()` uses target printer and subtarget info.
  - `decodeInst()` delegates to `MCDisassembler::getInstruction()`.
- Dependencies: LLVM MC disassembly/printing classes.
- Integration role: used by benchmark preview/debug tooling, not by main measurement logic.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Error.cpp`
- Purpose: defines custom error types and their logging/error-code behavior.
- Important symbols:
  - `ClusteringError`
  - `SnippetExecutionFailure` base
  - `SnippetSegmentationFault`
  - `SnippetSignal`
  - `PerfCounterNotFullyEnabled`
- Dependencies: `llvm-config` for Unix signal-string logging.
- Integration role: gives exegesis domain-specific failures that can be surfaced without crashing.
- Risks: most errors are intentionally “inconvertible”, so callers must keep them in LLVM `Error` form rather than relying on `std::error_code`.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Error.h`
- Purpose: declares custom error classes.
- Important symbols:
  - `Failure` is a convenience `StringError`.
  - `SnippetSegmentationFault` carries fault address.
  - `SnippetSignal` carries signal number.
- Integration role: heavily used across benchmark execution, clustering, and perf helpers.
- Study notes: `SnippetExecutionFailure` is the base category for non-fatal snippet crashes during benchmarking.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/LatencyBenchmarkRunner.cpp`
- Purpose: metric-specific runner for latency and inverse throughput.
- Important symbols:
  - Constructor enforces mode is `Latency` or `InverseThroughput`.
  - `runMeasurements()` repeats counter sampling, gathers validation counters, and aggregates via `Benchmark::ResultAggregationModeE`.
  - Helper functions `computeVariance`, `findMin`, `findMax`, `findMean`.
- Dependencies: `BenchmarkRunner`, target perf counter metadata via `LLVMState::getPfmCounters()`.
- Integration role: plugs into `BenchmarkRunner` by implementing only measurement collection/aggregation.
- Risks:
  - `MinVariance` is only sensible when each sample yields multiple values; code warns otherwise.
  - Validation counters are accumulated across repetitions, not normalized here.
- Study notes: cycle counter name comes from target-specific `PfmCountersInfo`, not hardcoded.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/LatencyBenchmarkRunner.h`
- Purpose: declaration for the latency/inverse-throughput runner.
- Important symbols: `ResultAggMode`, `NumMeasurements`, override of `runMeasurements()`.
- Integration role: thin subclass of `BenchmarkRunner`.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/LlvmState.cpp`
- Purpose: creates and caches LLVM target state used throughout exegesis.
- Important symbols:
  - `LLVMState::Create()` resolves triple/CPU, validates target/subtarget, creates `TargetMachine`, chooses `ExegesisTarget`, and selects real vs dummy perf counters.
  - Constructor builds reserved-register set, `RegisterAliasingTrackerCache`, `InstructionsCache`, opcode-name map, and register-name map.
  - `createTargetMachine()` clones a target machine for isolated use.
  - `canAssemble()` probes whether an `MCInst` can be encoded.
- Dependencies: `Target`, `RegisterAliasing`, LLVM target registry/parser/code emitter APIs.
- Integration role: foundational context object passed nearly everywhere.
- Risks:
  - Cross-compilation with `-mcpu=native` is explicitly rejected.
  - Register/opcode maps store `StringRef` keys backed by LLVM target metadata; safe here only because target objects outlive the maps.
- Study notes: target-specific unavailable registers are merged into reserved regs here, affecting all later register allocation/randomization.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/LlvmState.h`
- Purpose: public interface for the shared LLVM target state container.
- Important symbols:
  - Accessors for `TargetMachine`, `ExegesisTarget`, `MCInstrInfo`, `MCRegisterInfo`, `MCSubtargetInfo`, `RATC`, `InstructionsCache`, `PfmCounters`.
  - `getRegisterNumberFromName()`.
  - global `kNoRegister = "%noreg"`.
- Integration role: canonical dependency injection object for target-aware exegesis code.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/MCInstrDescView.cpp`
- Purpose: builds richer instruction/operand views over LLVM MC descriptors, with aliasing analysis.
- Important symbols:
  - `Variable` models tied explicit operands.
  - `Operand` unifies explicit and implicit operands, including register alias tracking and memory/immediate classification.
  - `Instruction::create()` expands explicit and implicit operands, assigns variables, computes def/use alias bitvectors, and caches deduplicated bitvectors via `BitVectorCache`.
  - `hasAliasing*` methods answer serialization/parallelization questions.
  - `AliasingConfigurations` enumerates def/use alias possibilities between two instructions.
  - `DumpMCOperand`/`DumpMCInst` are debug helpers.
- Dependencies: `RegisterAliasing`, LLVM MC descriptor/register APIs.
- Integration role: this is the semantic model snippet generators use instead of raw `MCInstrDesc`.
- Risks:
  - Several indices are stored in `uint8_t` optionals, so assumptions about operand/variable counts are capped below 256.
  - `hasMemoryOperands()` only checks explicit register memory operands; truly odd target encodings may need special handling elsewhere.
- Study notes: `Instruction` precomputes several bitvectors (`AllDefRegs`, `NonMemoryRegs`, etc.) specifically to make generation heuristics cheap.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/MCInstrDescView.h`
- Purpose: declarations for the instruction/operand/aliasing view layer.
- Important symbols:
  - `Instruction`
  - `InstructionsCache`
  - `RegisterOperandAssignment`
  - `AliasingRegisterOperands`
  - `AliasingConfigurations`
- Integration role: shared representation for serial/parallel snippet generation and debugging.
- Study notes: comments here explain the intended abstraction boundary better than the implementation.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Mips/CMakeLists.txt`
- Purpose: build rules for the MIPS exegesis target library.
- Important configuration:
  - Adds LLVM MIPS source/binary target include dirs.
  - Builds static `LLVMExegesisMips` from `Target.cpp`.
  - Depends on `MipsCommonTableGen`.
- Integration role: target-specific registration layer.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/Mips/Target.cpp`
- Purpose: MIPS `ExegesisTarget` implementation.
- Important symbols:
  - Debug-only `isInvalidMemoryInstr()` screens unsupported memory forms.
  - `fillMemoryOperands()` assumes a specific MIPS I-form memory operand layout.
  - `loadImmediate()` synthesizes GPR32/GPR64 immediate materialization sequences.
  - `setRegTo()` supports only GPR classes reliably.
  - `InitializeMipsExegesisTarget()` registers the singleton target.
- Dependencies: generated `MipsGenExegesis.inc`, target opcodes/register classes, `ExegesisTarget`.
- Integration role: provides scratch-memory register choice, operand filling, opcode availability, and register initialization for MIPS snippets.
- Risks:
  - Memory operand support is narrow; FI/Other forms are rejected only in debug builds.
  - `loadImmediate()` only handles values up to 32 bits and falls through to `llvm_unreachable()` otherwise.
  - Non-GPR initialization prints a warning and returns empty code, so benchmarks may become unreliable.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/MmapUtils.h`
- Purpose: Linux mmap syscall compatibility shims.
- Important configuration:
  - Defines `MAP_FIXED_NOREPLACE` as `MAP_FIXED` on old kernels.
  - Aliases `SYS_mmap` to `SYS_mmap2` on 32-bit architectures lacking `SYS_mmap`.
- Integration role: lets subprocess execution code compile/run across older Linux variants.
- Risks: the `MAP_FIXED` fallback loses the “do not replace existing mappings” safety guarantee.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/ParallelSnippetGenerator.cpp`
- Purpose: generates snippets meant to maximize parallel execution by avoiding def/use overlap and spreading memory accesses.
- Important symbols:
  - `instantiateMemoryOperands()` assigns scratch-memory offsets and duplicates instructions until at least `kMinNumDifferentAddresses`.
  - `RegRandomizationStrategy` controls register reuse patterns.
  - `generateSingleRegisterForInstrAvoidingDefUseOverlap()` and friends choose non-aliasing explicit registers while respecting implicit defs/uses and tied operands.
  - `generateCodeTemplates()` classifies self-aliasing cases and emits one or more `CodeTemplate`s with explanatory `Info`.
- Dependencies: `BenchmarkRunner::ScratchSpace`, `MCInstrDescView`, `Target`, LLVM random helpers.
- Integration role: main generator for uops/throughput-style measurements where dependencies should be minimized.
- Risks:
  - Heuristics are register-pressure-sensitive; failure to find a legal assignment returns an empty template set.
  - Memory duplication assumes max access size from the target is sufficient to avoid overlap.
- Study notes: tied operands force generation of multiple instruction instances; untied cases often stop after one.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/ParallelSnippetGenerator.h`
- Purpose: declaration for the parallel snippet generator.
- Important symbols:
  - `generateCodeTemplates()`
  - `kMinNumDifferentAddresses = 6`
  - `instantiateMemoryOperands()`
- Integration role: subclass of `SnippetGenerator` specialized for dependency-free snippets.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/PerfHelper.cpp`
- Purpose: libpfm/perf_event integration and dummy-counter fallback.
- Important symbols:
  - `pfmInitialize()/pfmTerminate()`
  - `PerfEvent` encodes a pfm event string into `perf_event_attr`.
  - `ConfiguredEvent` opens and reads a Linux perf event fd.
  - `CounterGroup` groups one main event plus validation counters under a shared schedule/enable state.
  - Dummy event path returns fixed value `42`.
- Dependencies: optional `libpfm`, Linux `perf_event_open`, `ioctl`, `read`.
- Integration role: target-created counters ultimately use this abstraction.
- Risks:
  - Behavior changes sharply when `HAVE_LIBPFM` is off; many methods devolve to stubbed errors/dummy values.
  - Reads fail if counters were not fully scheduled; this is surfaced as `PerfCounterNotFullyEnabled`.
  - Filtering by `FunctionBytes` is in the API but the basic implementation ignores it.
- Study notes: validation counters are just additional grouped counters, not a separate measurement mechanism.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/PerfHelper.h`
- Purpose: declares perf counter abstractions.
- Important symbols: `PerfEvent`, `ConfiguredEvent`, `CounterGroup`, `DummyEventString`.
- Integration role: this is the counter API used by `ExegesisTarget::createCounter()` implementations.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/PowerPC/CMakeLists.txt`
- Purpose: build rules for the PowerPC exegesis target library.
- Important configuration: includes PowerPC target dirs, builds `LLVMExegesisPowerPC`, depends on `PowerPCCommonTableGen`.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/PowerPC/Target.cpp`
- Purpose: PowerPC `ExegesisTarget` implementation.
- Important symbols:
  - `getScratchMemoryRegister()` uses `R13/X13` despite ABI reservation because benchmarks are single-threaded.
  - `fillMemoryOperands()` handles tied-register offset quirks and X-form memory ops.
  - `setRegTo()` covers GPR, scalar FP, vector, and VSX classes via scratch GPR `X11`.
  - `InitializePowerPCExegesisTarget()` registers the target.
- Dependencies: generated `PPCGenExegesis.inc`, PPC opcodes/register classes.
- Integration role: PowerPC-specific operand materialization and register initialization.
- Risks:
  - Several register classes are initialized approximately, not bit-exactly, especially 128-bit/vector cases.
  - Unsupported SPE and other unknown classes only warn and return empty sequences.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/ProgressMeter.h`
- Purpose: generic progress/ETA utilities.
- Important symbols:
  - `SimpleMovingAverage`
  - `ProgressMeter`
  - RAII `ProgressMeterStep`, which measures elapsed time on scope exit.
- Dependencies: LLVM formatting/raw_ostream, chrono.
- Integration role: standalone utility for long-running analysis/benchmark loops.
- Risks: ETA is based on simple average of prior steps, so highly non-uniform workloads will produce noisy estimates.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/RISCV/CMakeLists.txt`
- Purpose: build rules for the RISC-V exegesis target library.
- Important configuration:
  - Builds `RISCVExegesisPreprocessing.cpp`, `RISCVExegesisPostprocessing.cpp`, and `Target.cpp`.
  - Links `CodeGen`, `RISCV`, `Exegesis`, `MC`, etc.
- Integration role: packages RISC-V target support plus custom machine passes.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/RISCV/RISCVExegesisPasses.h`
- Purpose: declares custom RISC-V machine passes used by exegesis.
- Important symbols:
  - `createRISCVPreprocessingPass()`
  - `createRISCVPostprocessingPass()`
- Integration role: target hooks add these around standard RISCV CSR/VSETVLI expansion passes.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/RISCV/RISCVExegesisPostprocessing.cpp`
- Purpose: late machine pass replacing some virtual operands in VSETVL/FRM-related pseudos with physical GPRs.
- Important symbols:
  - `allocateGPRRegister()` chooses an unused allocatable caller-saved-ish GPR, falling back to `X5`.
  - `processVSETVL()` fixes AVL and result operands.
  - `processWriteFRM()` fixes FRM dest regs.
  - `runOnMachineFunction()` applies transforms and clears remaining virtual regs if changed.
- Dependencies: `MachineFunctionPass`, `MachineRegisterInfo`, RISCV opcode/register-class metadata.
- Integration role: cleans up exegesis-generated pseudo sequences so final code can assemble.
- Risks: allocator is intentionally simplistic and global-function-local, not liveness-aware.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/RISCV/RISCVExegesisPreprocessing.cpp`
- Purpose: early machine pass that rewrites physical AVL operands used by vector instructions into virtual registers before later insertion/allocation passes.
- Important symbols:
  - `processAVLOperand()` checks `RISCVII::hasVLOp`, then replaces physical VL reg uses with a fresh virtual GPR.
  - `runOnMachineFunction()` only runs when vector instructions are enabled.
- Dependencies: RISCV subtarget/register info, machine pass infrastructure.
- Integration role: prepares vector pseudos for later VSETVLI and register-allocation machinery.
- Risks: assumes the physical AVL register effectively has a single definition, as stated in the comment.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/RISCV/Target.cpp`
- Purpose: large RISC-V `ExegesisTarget` implementation, including RVV-specific snippet generation/config expansion and target-specific passes.
- Important symbols:
  - Hidden CLI knobs: `riscv-vlmax-for-vl`, `riscv-enumerate-rounding-modes`, `riscv-filter-config`.
  - `RISCVSnippetGenerator<BaseT>` decorates serial/parallel generators with RVV `vtype`/`AVL`/rounding-mode enumeration via `annotateWithVType()`.
  - Many RVV helpers: `isMaskedSibling`, `isIneligibleOfSerialSnippets`, `isVectorReduction`, `multiplyLMul`, `isRVVFloatingPointOp`, etc.
  - `ExegesisRISCVTarget` overrides opcode filtering, register initialization, loop-counter emission, memory operand filling, unavailable registers, operand randomization, custom snippet generators, instruction variant generation, and target-specific pass insertion.
  - `addTargetSpecificPasses()` wires preprocessing, VSETVLI insertion, CSR/VXRM setup, postprocessing, and pseudo expansion.
- Dependencies: `ParallelSnippetGenerator`, `SerialSnippetGenerator`, RISCV MC/codegen support, generated `RISCVGenExegesis.inc`, machine-pass builders.
- Integration role: this is one of the most specialized targets; it adapts generic exegesis logic to RVV pseudos, CSR state, and RISC-V register/memory conventions.
- Risks:
  - RVV config explosion is controlled heuristically and truncated by `MaxConfigsPerOpcode`.
  - Some immediate/randomization choices are placeholders (`0`, `X5`, etc.), favoring legal encodings over semantic richness.
  - `getIgnoredOpcodeReasonOrNull()` uses a remembered-MC-opcode trick for RVV pseudo families; comment admits it is imperfect.
  - Memory filling currently ignores `Offset` in most cases.
- Study notes: for RISC-V, the real complexity is not measurement but making legal, meaningful RVV machine code from pseudos.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/RegisterAliasing.cpp`
- Purpose: computes register alias closures and caches them.
- Important symbols:
  - `getAliasedBits()`
  - `RegisterAliasingTracker` constructors for register classes or single physical registers
  - `RegisterAliasingTrackerCache` lazy cache
  - `debugString()`
- Dependencies: LLVM `MCRegAliasIterator`, `BitVector`, `PackedVector`.
- Integration role: underpinning for instruction dependency analysis and register assignment heuristics.
- Risks: `Origins` uses a fixed-width packed vector sized for up to 1024 physical registers.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/RegisterAliasing.h`
- Purpose: declares register alias tracking utilities.
- Important symbols:
  - `RegisterAliasingTracker::sourceBits()/aliasedBits()/getOrigin()`
  - `RegisterAliasingTrackerCache`
  - inline `remove(BitVector&, const BitVector&)`
- Integration role: low-level utility layer used heavily by `MCInstrDescView` and snippet generators.
- Study notes: reserved registers are filtered at cache-construction time, not per query.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/RegisterValue.cpp`
- Purpose: materializes predefined floating-point test values and returns their bit patterns.
- Important symbols:
  - `getFloatValue()`
  - `bitcastFloatValue()`
- Dependencies: `APFloat`, `APInt`.
- Integration role: helper for register-initialization scenarios where exegesis wants well-known FP edge values.
- Risks: only handles the enumerated predefined values; callers must choose matching `fltSemantics`.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/RegisterValue.h`
- Purpose: declares target-independent register-value containers and predefined FP values.
- Important symbols:
  - `RegisterValue`
  - `PredefinedValues`
  - `bitcastFloatValue()`
- Integration role: data model for value-sensitive experiments.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/ResultAggregator.cpp`
- Purpose: aggregates results across repeated full benchmark runs.
- Important symbols:
  - `DefaultResultAggregator` leaves measurements unchanged and just appends snippets.
  - `MinimumResultAggregator` takes per-field minima.
  - `MiddleHalfResultAggregator` turns measurements into pairwise differences and renormalizes by instruction/snippet count.
  - `ResultAggregator::CreateAggregator()` maps `Benchmark::RepetitionModeE` to implementation.
- Dependencies: `BenchmarkResult`.
- Integration role: post-processing stage above single benchmark execution.
- Risks:
  - `MiddleHalfResultAggregator` assumes a specific benchmark layout where subtraction between paired runs is meaningful.
  - `DefaultResultAggregator::AggregateMeasurement()` is intentionally empty, so only snippet bytes are combined.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/ResultAggregator.h`
- Purpose: declares result aggregation strategy interface.
- Important symbols: `CreateAggregator()`, `AggregateResults()`, pure virtual `AggregateMeasurement()`.
- Integration role: strategy abstraction for benchmark repetition modes.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/SchedClassResolution.cpp`
- Purpose: resolves LLVM scheduling classes into analysis-friendly forms and idealized processor-resource pressure points.
- Important symbols:
  - `getNonRedundantWriteProcRes()` removes purely redundant super-resource usage from sched model data.
  - `distributePressure()` and `computeIdealizedProcResPressure()` derive an even distribution over proc-resource subunits/groups.
  - `ResolvedSchedClass::resolveSchedClassId()` resolves variant sched classes using a concrete `MCInst`.
  - `ResolvedSchedClass::getAsPoint()` converts sched-model info into synthetic benchmark points for latency, uops, or inverse throughput comparison.
- Dependencies: LLVM sched model/MCA support, `BenchmarkResult`.
- Integration role: bridges static scheduling metadata and measured clustering/analysis.
- Risks:
  - `AcquireAtCycle > 0` is asserted unsupported.
  - Proc-resource group distribution is an idealization, not a true hardware prediction.
- Study notes: this file explains how exegesis turns LLVM’s denormalized sched data into comparable measurement-space points.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/SchedClassResolution.h`
- Purpose: declarations for sched-class resolution utilities.
- Important symbols:
  - `computeIdealizedProcResPressure()`
  - `ResolvedSchedClass`
- Integration role: analysis-side static model representation for comparison against measured results.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/SerialSnippetGenerator.cpp`
- Purpose: generates snippets that force serial execution to expose latency/dependency behavior.
- Important symbols:
  - `getExecutionModes()` classifies an instruction into serializable modes using aliasing, tied regs, memory, or helper instructions.
  - `computeAliasingInstructions()` finds a second instruction that can create dependencies when needed.
  - `appendCodeTemplates()` emits concrete `CodeTemplate`s for each strategy.
  - `generateCodeTemplates()` chooses the first applicable execution class and errors if none work.
- Dependencies: `CodeTemplate`, `MCInstrDescView`, `Target`.
- Integration role: primary generator for latency-style benchmarks.
- Risks:
  - Memory-based serialization is only partially implemented.
  - Helper-instruction search is randomized and capped by `kMaxAliasingInstructions`, so coverage is heuristic.
- Study notes: serial generation prefers “intrinsic” serialization first, then explicit register aliasing, then two-instruction back-to-back forms.

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/SerialSnippetGenerator.h`
- Purpose: declaration for the serial snippet generator.
- Important symbols: override of `generateCodeTemplates()`.
- Integration role: `SnippetGenerator` specialization for dependency chains.
