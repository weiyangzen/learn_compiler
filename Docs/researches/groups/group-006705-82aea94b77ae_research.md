## `sources/llvm-project/llvm/lib/WindowsManifest/WindowsManifestMerger.cpp`
- Purpose: implements Windows manifest XML merging behind `WindowsManifestMerger`, with a libxml2-backed `WindowsManifestMergerImpl` and a `WindowsManifestError` error type.
- Key symbols/config: merge logic is driven by `MtNsHrefsPrefixes`, `namespaceOverrides`, `mergeAttributes`, `mergeNamespaces`, `treeMerge`, and post-pass cleanup via `checkAndStripPrefixes`; build behavior is split by `#if LLVM_ENABLE_LIBXML2`.
- Dependencies/integration: uses LLVM `Error`, `MemoryBuffer`, `Twine`, and libxml2 DOM APIs; integrated as a reusable manifest combiner for Windows tooling.
- Risks/study notes: code is namespace-heavy and mutates libxml nodes in place, so correctness depends on subtle default/prefixed namespace precedence rules; parse errors are reduced to a single boolean, so diagnostics are intentionally coarse.

## `sources/llvm-project/llvm/lib/XRay/BlockIndexer.cpp`
- Purpose: groups FDR records into per-process/per-thread blocks by implementing `RecordVisitor` methods on `BlockIndexer`.
- Key symbols/config: `CurrentBlock`, `Indices`, `visit(NewBufferRecord)`, and `flush()` define block boundaries; `WallclockRecord` is stored separately for later ordering.
- Dependencies/integration: consumes `FDRRecords` visitor callbacks and feeds `Trace.cpp`’s FDR reconstruction pipeline.
- Risks/study notes: `flush()` is the only place state is persisted, so missing a final flush loses a block; PID/TID defaults to `0` until seen, which matters for malformed streams.

## `sources/llvm-project/llvm/lib/XRay/BlockPrinter.cpp`
- Purpose: pretty-prints FDR blocks with block/preamble/body/metadata formatting on top of `RecordPrinter`.
- Key symbols/config: `CurrentState` controls layout; each `visit(...)` emits separators like `[New Block]`, `Preamble:`, `Body:`, `Metadata:`, `*`, `-`, and `***`.
- Dependencies/integration: wraps another printer/visitor (`RP`) and is intended for human-readable inspection of indexed FDR blocks.
- Risks/study notes: formatting is stateful rather than structural, so odd record orderings can yield awkward output even if records are still printable.

## `sources/llvm-project/llvm/lib/XRay/BlockVerifier.cpp`
- Purpose: validates legal state transitions inside one FDR block.
- Key symbols/config: `State`, `TransitionTable`, `transition()`, `verify()`, plus helpers `mask`, `number`, and `recordToString`.
- Dependencies/integration: used after block indexing in `Trace.cpp`; relies on LLVM `Error`/`createStringError`.
- Risks/study notes: behavior is fully table-driven, so new record kinds require table and terminal-state updates; `EndOfBuffer` is treated specially by ignoring non-`NewBuffer` followers.

## `sources/llvm-project/llvm/lib/XRay/CMakeLists.txt`
- Purpose: defines the `LLVMXRay` component library and its compilation unit list.
- Key symbols/config: `add_llvm_component_library(LLVMXRay ...)`, `ADDITIONAL_HEADER_DIRS`, and `LINK_COMPONENTS Support Object TargetParser`.
- Dependencies/integration: ties together FDR parsing, trace/profile logic, printers, and instrumentation-map code into one LLVM library.
- Risks/study notes: this file is the authoritative membership list; omitting a new source file here means it simply will not build into `LLVMXRay`.

## `sources/llvm-project/llvm/lib/XRay/FDRRecordProducer.cpp`
- Purpose: parses raw FDR bytes into typed `Record` objects.
- Key symbols/config: `MetadataRecordKinds`, `metadataRecordType()`, `isMetadataIntroducer()`, `findNextBufferExtent()`, and `FileBasedRecordProducer::produce()`.
- Dependencies/integration: depends on `XRayFileHeader`, `DataExtractor`, `RecordInitializer`, and record classes; first stage of FDR log loading in `Trace.cpp`.
- Risks/study notes: version-dependent semantics are central here (`EndOfBuffer` rejected for v2+, `CustomEventRecordV5` for v5, buffer-extents scanning for v3+); offset/accounting bugs would desynchronize the whole parse.

## `sources/llvm-project/llvm/lib/XRay/FDRRecords.cpp`
- Purpose: provides `apply()` dispatch for each FDR record type and stringification for `RecordKind`.
- Key symbols/config: one-line `apply(RecordVisitor&)` implementations and `Record::kindToString`.
- Dependencies/integration: core visitor plumbing used by all producers, consumers, verifiers, printers, and expanders.
- Risks/study notes: low algorithmic complexity, but every new record type must be wired through both visitor dispatch and `kindToString` to keep diagnostics complete.

## `sources/llvm-project/llvm/lib/XRay/FDRTraceExpander.cpp`
- Purpose: converts block-scoped FDR records into higher-level `XRayRecord` trace entries while maintaining thread/CPU/TSC state.
- Key symbols/config: `resetCurrentRecord()`, `BaseTSC`, `CPUId`, `PID`, `TID`, `IgnoringRecords`, `BuildingRecord`, and version-aware custom/typed event handling.
- Dependencies/integration: consumes verified/indexed FDR records and emits into a callback `C(...)`; used by `Trace.cpp`.
- Risks/study notes: correctness depends on TSC delta accumulation and buffer boundary semantics; `CallArgRecord` mutates the in-progress record, so ordering assumptions are strict.

## `sources/llvm-project/llvm/lib/XRay/FDRTraceWriter.cpp`
- Purpose: serializes XRay header and FDR records back into binary FDR format.
- Key symbols/config: `IndexedWriter`, `writeMetadata<Kind>()`, constructor header emission, and `visit(...)` methods for each record type.
- Dependencies/integration: depends on endian-aware LLVM writer utilities and the same record model used by the reader.
- Risks/study notes: metadata payloads are hard-capped/padded to 16 bytes, and function-record bit packing must stay consistent with `RecordInitializer` and runtime format definitions.

## `sources/llvm-project/llvm/lib/XRay/FileHeaderReader.cpp`
- Purpose: reads the fixed-size 32-byte `XRayFileHeader` from a `DataExtractor`.
- Key symbols/config: `readBinaryFormatHeader`, field order (`Version`, `Type`, bitfield, `CycleFrequency`, `FreeFormData`), and explicit offset-progress checks.
- Dependencies/integration: shared by both naive and FDR log loaders in `Trace.cpp`.
- Risks/study notes: endianness is assumed by caller; `FreeFormData` is copied with raw `memcpy`, so malformed short buffers would be dangerous if earlier size/offset checks were bypassed.

## `sources/llvm-project/llvm/lib/XRay/InstrumentationMap.cpp`
- Purpose: loads XRay sled/instrumentation maps from object files or YAML into `InstrumentationMap`.
- Key symbols/config: `loadObj`, `loadYAML`, `loadInstrumentationMap`, relocation handling, supported arch filter, and runtime-like function-id generation.
- Dependencies/integration: heavy use of LLVM Object, ELF, relocation, filesystem, and YAML support; bridges compiled binaries/test YAML into XRay tooling.
- Risks/study notes: object parsing is architecture- and format-constrained, relocation logic is nuanced, and function-id assignment intentionally mirrors runtime behavior but is duplicated here.

## `sources/llvm-project/llvm/lib/XRay/LogBuilderConsumer.cpp`
- Purpose: implements simple FDR record consumers: one that stores records and one that pipelines visitors.
- Key symbols/config: `LogBuilderConsumer::consume`, `PipelineConsumer::consume`, null-record rejection, and `joinErrors` accumulation.
- Dependencies/integration: depends on `FDRRecordConsumer.h`; used to collect produced records or fan them out through multiple visitors.
- Risks/study notes: `PipelineConsumer` reuses the same moved-in record across visitors correctly via `R->apply`, but any visitor side effects are shared and ordered.

## `sources/llvm-project/llvm/lib/XRay/Profile.cpp`
- Purpose: implements XRay profiling data structures, binary profile loading, profile merging, path interning, and profile reconstruction from traces.
- Key symbols/config: trie-backed `internPath`/`expandPath`, `mergeProfilesByThread`, `mergeProfilesByStack`, `loadProfile`, and `profileFromTrace`.
- Dependencies/integration: uses `DataExtractor`, filesystem mapping, LLVM containers/algorithms, and `Trace`; converts trace execution into aggregated path timing data.
- Risks/study notes: path interning is central and ID-based; malformed binary profiles produce precise parse errors, while `profileFromTrace` assumes balanced enough enter/exit events to rebuild call stacks.

## `sources/llvm-project/llvm/lib/XRay/RecordInitializer.cpp`
- Purpose: decodes each concrete FDR record payload from a byte stream into record fields.
- Key symbols/config: per-record `visit(...)` decoders, `MetadataRecord::kMetadataBodySize`, version-aware custom-event decoding, and function-record bit unpacking.
- Dependencies/integration: used by `FDRRecordProducer` after deciding which record subclass to instantiate.
- Risks/study notes: this is the byte-level ABI contract for FDR logs; offset adjustment/padding logic is subtle, and function records intentionally decrement `OffsetPtr` to re-read the introducer byte as part of a 32-bit word.

## `sources/llvm-project/llvm/lib/XRay/RecordPrinter.cpp`
- Purpose: renders individual XRay/FDR records as human-readable text.
- Key symbols/config: `formatv`-based `visit(...)` methods and type-specific formatting for metadata, function records, arguments, and custom payloads.
- Dependencies/integration: used directly and by `BlockPrinter`.
- Risks/study notes: mainly diagnostic code; `TypedEventRecord` formatting string visibly lacks a closing `>` in this file, which is worth checking if output looks odd.

## `sources/llvm-project/llvm/lib/XRay/Trace.cpp`
- Purpose: top-level XRay trace loader for naive binary, FDR binary, and YAML formats.
- Key symbols/config: `loadNaiveFormatLog`, `loadFDRLog`, `loadYAMLLog`, `loadTraceFile`, and `loadTrace`; FDR path chains producer -> indexer -> verifier -> expander.
- Dependencies/integration: depends on most XRay parsing helpers plus filesystem/memory mapping and YAML.
- Risks/study notes: format/version dispatch is explicit and conservative; FDR block sorting compares wallclock seconds and nanos with `&&`, which is a notable comparator detail to inspect closely.

## `sources/llvm-project/llvm/projects/CMakeLists.txt`
- Purpose: discovers and registers external LLVM subprojects plus special-cased runtime/test projects.
- Key symbols/config: directory `GLOB`, `add_llvm_external_project`, exclusion list, and conditional runtime additions under `LLVM_BUILD_RUNTIME`.
- Dependencies/integration: integrates external project trees into the main LLVM CMake build graph.
- Risks/study notes: `GLOB` means CMake reconfiguration is needed when project directories change, and special-case lists must stay synchronized with repository layout/policy.

## `sources/llvm-project/llvm/runtimes/CMakeLists.txt`
- Purpose: orchestrates LLVM runtimes and builtins as external projects, including per-target builds, passthrough configuration, tests, install targets, and multilib generation.
- Key symbols/config: `COMMON_CMAKE_ARGS`, `get_compiler_rt_path`, `builtin_default_target`, `builtin_register_target`, `runtime_default_target`, `runtime_register_target`, target/test dependency assembly, and many `LLVM_*`/`RUNTIMES_*` knobs.
- Dependencies/integration: central glue between top-level LLVM, compiler-rt, libc++, openmp, flang-rt, libclc, builtins, and lit/test infrastructure.
- Risks/study notes: this file is highly stateful and target-matrix driven; Darwin checks, passthrough prefix rules, and custom target aliasing are all places where small changes can cause large build-graph regressions.

## `sources/llvm-project/llvm/test/Analysis/CostModel/AArch64/lit.local.cfg`
- Purpose: gates AArch64 cost-model tests on target availability.
- Key symbols/config: `if not "AArch64" in config.root.targets: config.unsupported = True`.
- Dependencies/integration: lit local config, inherited by tests in this directory.
- Risks/study notes: silent skip behavior is expected; useful as a minimal template for target-scoped test directories.

## `sources/llvm-project/llvm/test/Analysis/CostModel/AMDGPU/lit.local.cfg`
- Purpose: target-gates AMDGPU cost-model tests.
- Key symbols/config: checks `"AMDGPU"` in `config.root.targets`.
- Dependencies/integration: lit local directory configuration.
- Risks/study notes: same pattern as other target-specific lit guards.

## `sources/llvm-project/llvm/test/Analysis/CostModel/ARM/lit.local.cfg`
- Purpose: target-gates ARM cost-model tests.
- Key symbols/config: `"ARM"` membership test against `config.root.targets`.
- Dependencies/integration: lit.
- Risks/study notes: only affects test discoverability, not test semantics.

## `sources/llvm-project/llvm/test/Analysis/CostModel/NVPTX/lit.local.cfg`
- Purpose: target-gates NVPTX cost-model tests.
- Key symbols/config: `"NVPTX"` check in `config.root.targets`.
- Dependencies/integration: lit.
- Risks/study notes: straightforward skip guard.

## `sources/llvm-project/llvm/test/Analysis/CostModel/PowerPC/lit.local.cfg`
- Purpose: target-gates PowerPC cost-model tests.
- Key symbols/config: `"PowerPC"` membership check.
- Dependencies/integration: lit.
- Risks/study notes: same minimal per-target gating idiom.

## `sources/llvm-project/llvm/test/Analysis/CostModel/RISCV/lit.local.cfg`
- Purpose: target-gates RISCV cost-model tests.
- Key symbols/config: `"RISCV"` check in `config.root.targets`.
- Dependencies/integration: lit.
- Risks/study notes: no extra suffix/substitution behavior here.

## `sources/llvm-project/llvm/test/Analysis/CostModel/SystemZ/lit.local.cfg`
- Purpose: target-gates SystemZ cost-model tests.
- Key symbols/config: `"SystemZ"` check.
- Dependencies/integration: lit.
- Risks/study notes: same pattern as sibling directories.

## `sources/llvm-project/llvm/test/Analysis/CostModel/WebAssembly/lit.local.cfg`
- Purpose: target-gates WebAssembly cost-model tests.
- Key symbols/config: `"WebAssembly"` check.
- Dependencies/integration: lit.
- Risks/study notes: simple configuration-only file.

## `sources/llvm-project/llvm/test/Analysis/CostModel/X86/lit.local.cfg`
- Purpose: target-gates X86 cost-model tests.
- Key symbols/config: `"X86"` check.
- Dependencies/integration: lit.
- Risks/study notes: same as above.

## `sources/llvm-project/llvm/test/Analysis/Delinearization/lit.local.cfg`
- Purpose: narrows file discovery for delinearization tests to LLVM IR files.
- Key symbols/config: `config.suffixes = [".ll"]`.
- Dependencies/integration: lit local config for this analysis suite.
- Risks/study notes: non-`.ll` helper files in the directory are ignored by design.

## `sources/llvm-project/llvm/test/Analysis/DotMachineCFG/AMDGPU/lit.local.cfg`
- Purpose: target-gates AMDGPU DotMachineCFG analysis tests.
- Key symbols/config: `"AMDGPU"` check in `config.root.targets`.
- Dependencies/integration: lit.
- Risks/study notes: purely skip logic.

## `sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/dummy_2D_vocab.json`
- Purpose: valid IR2Vec test vocabulary with 2-dimensional embeddings for opcodes, types, and argument categories.
- Key symbols/config: top-level required sections are `Opcodes`, `Types`, and `Arguments`; includes many canonical LLVM opcode/type names and compare predicates.
- Dependencies/integration: test input for IR2Vec vocabulary loader/validator.
- Risks/study notes: useful baseline for schema and expected naming; dimensions are consistent across all vectors.

## `sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/dummy_3D_nonzero_arg_vocab.json`
- Purpose: valid IR2Vec vocabulary where only `Arguments` embeddings are non-zero.
- Key symbols/config: 3D vectors, zero-filled `Opcodes`/`Types`, non-zero semantic labels for function/pointer/constant/variable and cmp predicates.
- Dependencies/integration: isolates contribution of argument embeddings in tests.
- Risks/study notes: good fixture for verifying aggregation logic does not depend on opcode/type signal.

## `sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/dummy_3D_nonzero_opc_vocab.json`
- Purpose: valid 3D IR2Vec vocabulary where opcode vectors dominate and other sections are mostly zero.
- Key symbols/config: broad opcode coverage, including newer `PtrToAddr`; `Arguments` mostly zero except `ICMP_sge`/etc. with one non-zero entry.
- Dependencies/integration: tests opcode-centric embedding paths.
- Risks/study notes: mixed non-zero sparsity is deliberate; case-sensitive opcode spellings matter.

## `sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/dummy_3D_nonzero_type_vocab.json`
- Purpose: valid 3D IR2Vec vocabulary where only type embeddings are meaningful.
- Key symbols/config: zero-filled `Opcodes`, typed vectors in `Types`, minimal `Arguments`.
- Dependencies/integration: isolates type-feature handling in IR2Vec tests.
- Risks/study notes: smaller `Arguments` set than other fixtures suggests loader must tolerate category subsets if schema rules permit.

## `sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/dummy_3D_vocab.json`
- Purpose: tiny synthetic IR2Vec vocabulary with lowercase names and 3D embeddings.
- Key symbols/config: only five opcodes plus one dummy type/argument category.
- Dependencies/integration: minimalist positive test input.
- Risks/study notes: naming style differs from the larger fixtures, so it is useful for testing exact parser expectations around casing and normalization.

## `sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/dummy_5D_vocab.json`
- Purpose: valid 5D IR2Vec vocabulary with floating-point and integer-valued components.
- Key symbols/config: larger vector width, mixed sign values, small opcode/type/argument set.
- Dependencies/integration: tests dimensionality handling beyond 2D/3D and non-integer JSON numbers.
- Risks/study notes: good coverage for parser numeric robustness and vector-width consistency checks.

## `sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/incorrect_vocab1.json`
- Purpose: intentionally malformed IR2Vec vocabulary missing the required sectioned schema.
- Key symbols/config: flattens entries directly at the top level instead of using `Opcodes`/`Types`/`Arguments`.
- Dependencies/integration: negative test input for schema validation.
- Risks/study notes: useful for confirming that loaders reject structurally wrong but syntactically valid JSON.

## `sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/incorrect_vocab2.json`
- Purpose: intentionally incomplete IR2Vec vocabulary missing `Types`.
- Key symbols/config: has `Opcodes` and `Arguments` only.
- Dependencies/integration: negative test fixture.
- Risks/study notes: validates required-section enforcement.

## `sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/incorrect_vocab3.json`
- Purpose: intentionally incomplete IR2Vec vocabulary missing `Arguments`.
- Key symbols/config: has `Opcodes` and `Types` only.
- Dependencies/integration: negative loader test.
- Risks/study notes: complements `incorrect_vocab2.json` by checking the other missing-section path.

## `sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/incorrect_vocab4.json`
- Purpose: intentionally dimension-inconsistent IR2Vec vocabulary.
- Key symbols/config: `Types.dummyTy` has six elements while other vectors have three.
- Dependencies/integration: negative validation input.
- Risks/study notes: specifically targets vector-width consistency rather than schema presence.

## `sources/llvm-project/llvm/test/Analysis/Lint/lit.local.cfg`
- Purpose: restricts Lint analysis tests to LLVM IR files.
- Key symbols/config: `config.suffixes = [".ll"]`.
- Dependencies/integration: lit local config.
- Risks/study notes: avoids accidental treatment of helpers as tests.

## `sources/llvm-project/llvm/test/Analysis/LoopCacheAnalysis/PowerPC/lit.local.cfg`
- Purpose: target-gates PowerPC loop-cache-analysis tests.
- Key symbols/config: `"PowerPC"` membership check.
- Dependencies/integration: lit.
- Risks/study notes: same directory-scoped skip pattern as other target-specific suites.

## `sources/llvm-project/llvm/test/Analysis/UniformityAnalysis/AMDGPU/lit.local.cfg`
- Purpose: target-gates AMDGPU uniformity-analysis tests.
- Key symbols/config: `"AMDGPU"` check.
- Dependencies/integration: lit.
- Risks/study notes: minimal gating only.

## `sources/llvm-project/llvm/test/Analysis/UniformityAnalysis/NVPTX/lit.local.cfg`
- Purpose: target-gates NVPTX uniformity-analysis tests.
- Key symbols/config: `"NVPTX"` check.
- Dependencies/integration: lit.
- Risks/study notes: simple skip config.

## `sources/llvm-project/llvm/test/Bindings/OCaml/Utils/lit.local.cfg`
- Purpose: marks this directory as utility-only, with no real tests.
- Key symbols/config: `config.suffixes = [".dummy"]`.
- Dependencies/integration: lit config preventing discovery of actual test files here.
- Risks/study notes: the file encodes intent explicitly; adding real tests here would require changing suffix handling.

## `sources/llvm-project/llvm/test/Bindings/OCaml/lit.local.cfg`
- Purpose: enables `.ml` tests and skips them if OCaml bindings are unavailable.
- Key symbols/config: `config.suffixes = [".ml"]` and `if not "ocaml" in config.root.llvm_bindings`.
- Dependencies/integration: lit plus OCaml bindings configuration from the root test setup.
- Risks/study notes: availability is feature-driven, so missing bindings manifest as skips rather than failures.

## `sources/llvm-project/llvm/test/Bindings/llvm-c/ARM/lit.local.cfg`
- Purpose: target-gates ARM llvm-c binding tests.
- Key symbols/config: `"ARM"` check in `config.root.targets`.
- Dependencies/integration: lit.
- Risks/study notes: pure configuration.

## `sources/llvm-project/llvm/test/Bindings/llvm-c/X86/lit.local.cfg`
- Purpose: target-gates X86 llvm-c binding tests.
- Key symbols/config: `"X86"` check.
- Dependencies/integration: lit.
- Risks/study notes: same standard target guard.

## `sources/llvm-project/llvm/test/Bitcode/stream-types.c`
- Purpose: lit-driven regression test for `llvm-bcanalyzer` stream-type detection across AST, diagnostics, incomplete bitstreams, and remarks bitstreams.
- Key symbols/config: only `RUN:`/`CHECK:` directives; no executable C content is relevant beyond acting as a carrier for sibling test inputs.
- Dependencies/integration: depends on `llvm-bcanalyzer` and FileCheck.
- Risks/study notes: validates diagnostic text and stream classification, including a specific length-multiple error for incomplete bitstreams.

## `sources/llvm-project/llvm/test/CMakeLists.txt`
- Purpose: configures LLVM’s lit test suites, shared test dependencies, feature booleans, and sub-suite registration.
- Key symbols/config: `llvm_canonicalize_cmake_booleans`, `configure_lit_site_cfg`, huge `LLVM_TEST_DEPENDS` list, `add_lit_testsuite`, `add_lit_testsuites`, and `add_subdirectory(FileCheck/TableGen/Unit)`.
- Dependencies/integration: central test build glue between LLVM tools, examples, bindings, optional features, and lit.
- Risks/study notes: dependency drift is a real maintenance risk; this file decides whether tests can run at all and whether targets appear under `check-*`.

## `sources/llvm-project/llvm/test/CodeGen/AArch64/Atomics/generate-tests.py`
- Purpose: generates AArch64 atomic CodeGen `.ll` tests instead of maintaining them manually.
- Key symbols/config: `Type`, `FPType`, `Aligned`, `AtomicOrder`, `Feature`, `FPFeature`, `all_atomicrmw/load/store/cmpxchg/fence`, `header`, and `write_lit_tests`.
- Dependencies/integration: Python stdlib only; run manually from llvm-project root to rewrite files under `llvm/test/CodeGen/AArch64/Atomics/`.
- Risks/study notes: emitted filenames and `RUN:` lines are derived from enum spellings, so renaming enums changes test paths/checks; comments note generated “unused result” cases for a specific codegen regression.

## `sources/llvm-project/llvm/test/CodeGen/AArch64/lit.local.cfg`
- Purpose: target-gates AArch64 codegen tests.
- Key symbols/config: `"AArch64"` check.
- Dependencies/integration: lit.
- Risks/study notes: no extra local behavior beyond gating.

## `sources/llvm-project/llvm/test/CodeGen/AMDGPU/lit.local.cfg`
- Purpose: target-gates AMDGPU codegen tests.
- Key symbols/config: `"AMDGPU"` check.
- Dependencies/integration: lit.
- Risks/study notes: standard guard.

## `sources/llvm-project/llvm/test/CodeGen/ARC/lit.local.cfg`
- Purpose: target-gates ARC codegen tests.
- Key symbols/config: `"ARC"` check.
- Dependencies/integration: lit.
- Risks/study notes: same minimal pattern.

## `sources/llvm-project/llvm/test/CodeGen/ARM/build-attributes-encoding.s`
- Purpose: regression test that ARM assembler encodes `.ARM.attributes` section contents and ULEB encodings correctly.
- Key symbols/config: `.cpu`, `.fpu`, many `.eabi_attribute` directives, and a full `llvm-readobj`/FileCheck dump expectation including raw section bytes.
- Dependencies/integration: uses `llvm-mc` and `llvm-readobj`; tests ARM ELF attribute encoding ABI details.
- Risks/study notes: this is a binary-format test, so any expected-byte mismatch is significant; it specifically covers tag/value encodings above 128.

## `sources/llvm-project/llvm/test/CodeGen/ARM/deprecated-asm.s`
- Purpose: checks deprecated ARM assembly warnings and `-no-deprecated-warn` suppression.
- Key symbols/config: two `RUN:` lines, `REQUIRES: asserts`, and a snippet containing `stmia r4!, {r12-r14}` intended to trigger warning/stats behavior.
- Dependencies/integration: uses `llvm-mc` with stats and FileCheck.
- Risks/study notes: this test is diagnostic-sensitive; output text or warning policy changes can break it even if codegen is unchanged.

## `sources/llvm-project/llvm/test/CodeGen/ARM/lit.local.cfg`
- Purpose: target-gates ARM codegen tests.
- Key symbols/config: `"ARM"` check.
- Dependencies/integration: lit.
- Risks/study notes: standard gating only.

## `sources/llvm-project/llvm/test/CodeGen/AVR/lit.local.cfg`
- Purpose: target-gates AVR codegen tests.
- Key symbols/config: `"AVR"` check.
- Dependencies/integration: lit.
- Risks/study notes: no custom behavior.

## `sources/llvm-project/llvm/test/CodeGen/BPF/BTF/print_btf.py`
- Purpose: ad-hoc BTF pretty-printer matching `bpftool`-style raw output for debugging test artifacts.
- Key symbols/config: `SafeDict`, kind/encoding maps, endian detection from magic, `print_btf()`, and per-kind decode branches for INT/STRUCT/ENUM/FUNC/etc.
- Dependencies/integration: Python stdlib only; intended for manual use with `llvm-objcopy --dump-section .BTF`.
- Risks/study notes: parser is deliberately permissive and warning-oriented rather than exception-heavy; helpful for understanding BTF layout and verifying generated metadata manually.

## `sources/llvm-project/llvm/test/CodeGen/BPF/assembler-disassembler-v4.s`
- Purpose: checks assembler/disassembler support for BPF v4 instructions and syntax additions.
- Key symbols/config: `llvm-mc -triple bpfel --mcpu=v4`, `llvm-objdump -d --mattr=+alu32`, and checks for `bswap`, sign-extending loads/casts, signed div/mod, and acquire/release ops.
- Dependencies/integration: tests instruction encoding/printing across assembler and disassembler.
- Risks/study notes: tightly coupled to textual disassembly syntax, not just binary encoding.

## `sources/llvm-project/llvm/test/CodeGen/BPF/assembler-disassembler.s`
- Purpose: comprehensive BPF assembler/disassembler round-trip test for arithmetic, branches, loads/stores, atomics, endian ops, helper calls, skb loads, and address-space casts.
- Key symbols/config: extensive `CHECK:` coverage against `llvm-mc --mcpu=v3` and `llvm-objdump --mattr=+alu32`.
- Dependencies/integration: broad ISA coverage test for both encoding and pretty-printing.
- Risks/study notes: comments document intentional disassembler quirks (`w1` vs `r1` rendering), which are important study notes when interpreting failures.

## `sources/llvm-project/llvm/test/CodeGen/BPF/disassemble-mcpu-v3.s`
- Purpose: verifies that `llvm-objdump --mcpu=v3` implicitly enables ALU32 decoding while `--mcpu=v2` does not.
- Key symbols/config: contrasting `V2` vs `V3` FileCheck prefixes around the same object file.
- Dependencies/integration: disassembler feature-selection regression test.
- Risks/study notes: small but important because it validates target CPU feature defaults, not instruction encoding itself.

## `sources/llvm-project/llvm/test/CodeGen/BPF/lit.local.cfg`
- Purpose: enables BPF codegen tests only on supported builds and excludes AIX.
- Key symbols/config: `"BPF"` target check and `"system-aix"` feature exclusion.
- Dependencies/integration: lit local config.
- Risks/study notes: extra platform exclusion here matters because many other `lit.local.cfg` files only gate on target presence.

## `sources/llvm-project/llvm/test/CodeGen/CSKY/fpu/lit.local.cfg`
- Purpose: target-gates CSKY FPU codegen tests.
- Key symbols/config: `"CSKY"` check.
- Dependencies/integration: lit.
- Risks/study notes: minimal guard.

## `sources/llvm-project/llvm/test/CodeGen/CSKY/lit.local.cfg`
- Purpose: target-gates CSKY codegen tests.
- Key symbols/config: `"CSKY"` check.
- Dependencies/integration: lit.
- Risks/study notes: standard pattern.

## `sources/llvm-project/llvm/test/CodeGen/DirectX/lit.local.cfg`
- Purpose: target-gates DirectX codegen tests.
- Key symbols/config: `"DirectX"` check.
- Dependencies/integration: lit.
- Risks/study notes: simple skip logic.

## `sources/llvm-project/llvm/test/CodeGen/Generic/lit.local.cfg`
- Purpose: disables generic codegen tests when no target triple is configured.
- Key symbols/config: `if not config.target_triple`.
- Dependencies/integration: lit.
- Risks/study notes: this gate is broader than backend-name checks and protects target-agnostic tests that still need a concrete triple.

## `sources/llvm-project/llvm/test/CodeGen/Hexagon/lit.local.cfg`
- Purpose: target-gates Hexagon codegen tests.
- Key symbols/config: `"Hexagon"` check.
- Dependencies/integration: lit.
- Risks/study notes: pure configuration.

## `sources/llvm-project/llvm/test/CodeGen/Lanai/lit.local.cfg`
- Purpose: target-gates Lanai codegen tests.
- Key symbols/config: `"Lanai"` check.
- Dependencies/integration: lit.
- Risks/study notes: standard guard.

## `sources/llvm-project/llvm/test/CodeGen/LoongArch/lit.local.cfg`
- Purpose: configures LoongArch codegen test discovery and adds an `extract-section` substitution with little-endian mode.
- Key symbols/config: custom `config.suffixes`, `extract_section_path`, substitution using `config.python_executable`, and `"LoongArch"` target gate.
- Dependencies/integration: lit plus `utils/extract-section.py`.
- Risks/study notes: the substitution encodes endian assumptions explicitly; helper script path must track source-tree layout.

## `sources/llvm-project/llvm/test/CodeGen/M68k/lit.local.cfg`
- Purpose: configures M68k codegen tests and adds an `extract-section` substitution with byte/hex formatting.
- Key symbols/config: custom suffixes, `extract_section_path`, substitution arguments `--byte-indicator --hex-width=2`, and `"M68k"` target gate.
- Dependencies/integration: lit plus shared utility script.
- Risks/study notes: local substitution changes test command vocabulary for the whole directory.

## `sources/llvm-project/llvm/test/CodeGen/MIR/AArch64/lit.local.cfg`
- Purpose: target-gates AArch64 MIR tests.
- Key symbols/config: imports `re` but only uses `"AArch64"` target check in the visible snippet.
- Dependencies/integration: lit.
- Risks/study notes: the unused import is harmless here but suggests neighboring configs may have more regex-heavy behavior.

## `sources/llvm-project/llvm/test/CodeGen/MIR/AMDGPU/lit.local.cfg`
- Purpose: target-gates AMDGPU MIR tests.
- Key symbols/config: `"AMDGPU"` check.
- Dependencies/integration: lit.
- Risks/study notes: minimal.

## `sources/llvm-project/llvm/test/CodeGen/MIR/ARM/lit.local.cfg`
- Purpose: target-gates ARM MIR tests.
- Key symbols/config: `"ARM"` check.
- Dependencies/integration: lit.
- Risks/study notes: standard skip config.

## `sources/llvm-project/llvm/test/CodeGen/MIR/Generic/lit.local.cfg`
- Purpose: disables generic MIR tests if the build lacks a native target feature.
- Key symbols/config: `if "native" not in config.available_features`.
- Dependencies/integration: lit.
- Risks/study notes: unlike backend-name checks, this is environment-sensitive.

## `sources/llvm-project/llvm/test/CodeGen/MIR/Hexagon/lit.local.cfg`
- Purpose: target-gates Hexagon MIR tests.
- Key symbols/config: `"Hexagon"` check.
- Dependencies/integration: lit.
- Risks/study notes: straightforward.

## `sources/llvm-project/llvm/test/CodeGen/MIR/Mips/lit.local.cfg`
- Purpose: target-gates Mips MIR tests.
- Key symbols/config: `"Mips"` check.
- Dependencies/integration: lit.
- Risks/study notes: minimal.

## `sources/llvm-project/llvm/test/CodeGen/MIR/NVPTX/lit.local.cfg`
- Purpose: target-gates NVPTX MIR tests.
- Key symbols/config: `"NVPTX"` check.
- Dependencies/integration: lit.
- Risks/study notes: standard.

## `sources/llvm-project/llvm/test/CodeGen/MIR/PowerPC/lit.local.cfg`
- Purpose: target-gates PowerPC MIR tests.
- Key symbols/config: `"PowerPC"` check.
- Dependencies/integration: lit.
- Risks/study notes: simple skip file.

## `sources/llvm-project/llvm/test/CodeGen/MIR/RISCV/lit.local.cfg`
- Purpose: target-gates RISCV MIR tests.
- Key symbols/config: `"RISCV"` check.
- Dependencies/integration: lit.
- Risks/study notes: no special local config.

## `sources/llvm-project/llvm/test/CodeGen/MIR/WebAssembly/lit.local.cfg`
- Purpose: target-gates WebAssembly MIR tests.
- Key symbols/config: `"WebAssembly"` check.
- Dependencies/integration: lit.
- Risks/study notes: standard guard.

## `sources/llvm-project/llvm/test/CodeGen/MIR/X86/lit.local.cfg`
- Purpose: target-gates X86 MIR tests.
- Key symbols/config: `"X86"` check.
- Dependencies/integration: lit.
- Risks/study notes: configuration-only.

## `sources/llvm-project/llvm/test/CodeGen/MIR2Vec/Inputs/mir2vec_dummy_2D_vocab.json`
- Purpose: valid MIR2Vec vocabulary fixture with 2D embeddings.
- Key symbols/config: required sections are `Opcodes`, `CommonOperands`, `PhysicalRegisters`, and `VirtualRegisters`; uses x86-like opcode/register classes.
- Dependencies/integration: test input for MIR2Vec vocabulary parser/consumer.
- Risks/study notes: consistent vector dimensions make it a positive baseline.

## `sources/llvm-project/llvm/test/CodeGen/MIR2Vec/Inputs/mir2vec_dummy_3D_vocab.json`
- Purpose: larger valid MIR2Vec vocabulary with 3D embeddings and broader opcode coverage.
- Key symbols/config: realistic instruction names (`MOV`, `LEA`, `CALL`, `COPY`) plus operand/register categories.
- Dependencies/integration: positive loader/embedding test input.
- Risks/study notes: helpful for checking nontrivial schema population while remaining human-readable.

## `sources/llvm-project/llvm/test/CodeGen/MIR2Vec/Inputs/mir2vec_inconsistent_dims.json`
- Purpose: intentionally malformed MIR2Vec vocabulary with inconsistent vector widths across categories.
- Key symbols/config: `Opcodes`, `CommonOperands`, `PhysicalRegisters`, and `VirtualRegisters` contain differing lengths.
- Dependencies/integration: negative validation fixture.
- Risks/study notes: targets dimension-consistency checks rather than missing-key checks.

## `sources/llvm-project/llvm/test/CodeGen/MIR2Vec/Inputs/mir2vec_invalid_vocab.json`
- Purpose: intentionally invalid MIR2Vec vocabulary with the wrong top-level schema.
- Key symbols/config: uses `invalid_structure` instead of expected category keys.
- Dependencies/integration: negative parser test.
- Risks/study notes: syntactically valid JSON but semantically wrong.

## `sources/llvm-project/llvm/test/CodeGen/MIR2Vec/Inputs/mir2vec_zero_vocab.json`
- Purpose: edge-case MIR2Vec vocabulary where all embeddings are empty vectors.
- Key symbols/config: all required sections exist, but each entry maps to `[]`.
- Dependencies/integration: tests zero-dimension or empty-embedding handling.
- Risks/study notes: useful for clarifying whether the implementation permits degenerate embedding spaces.

## `sources/llvm-project/llvm/test/CodeGen/MLRegAlloc/Inputs/interactive_main.py`
- Purpose: tiny interactive advisor harness for ML register allocation tests.
- Key symbols/config: nested `Advisor` class, `advice()` scanning `tensor_values` for a `mask` feature, and `interactive_host.run_interactive`.
- Dependencies/integration: depends on local `log_reader` and `interactive_host`; intended as a simple deterministic advisor.
- Risks/study notes: returns the first legal register or `-1` for invalid/no choice, so it is best understood as a debugging/reference advisor, not a policy model.

## `sources/llvm-project/llvm/test/CodeGen/MSP430/lit.local.cfg`
- Purpose: target-gates MSP430 codegen tests.
- Key symbols/config: `"MSP430"` check.
- Dependencies/integration: lit.
- Risks/study notes: no special behavior.

## `sources/llvm-project/llvm/test/CodeGen/Mips/lit.local.cfg`
- Purpose: target-gates Mips codegen tests.
- Key symbols/config: `"Mips"` check.
- Dependencies/integration: lit.
- Risks/study notes: standard local config.

## `sources/llvm-project/llvm/test/CodeGen/Mips/mips-shf-gprel.s`
- Purpose: regression test that `.sdata` and `.sbss` get correct MIPS section types and `SHF_MIPS_GPREL` flags.
- Key symbols/config: emits `.sdata`/`.sbss` and checks `llvm-readobj -S` output.
- Dependencies/integration: assembler/object-reader ELF flag test for MIPS.
- Risks/study notes: this is binary metadata validation, not instruction codegen.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/atomicrmw.py`
- Purpose: manual generator for NVPTX `atomicrmw` tests across architectures, scopes, orderings, addrspaces, datatypes, and operations.
- Key symbols/config: templates `atomicrmw_func`/`run_statement`, mappings `SCOPE_LLVM_TO_PTX` and `ADDRSPACE_NUM_TO_ADDRSPACE`, plus sliced generation strategy in `__main__`.
- Dependencies/integration: Python stdlib only; used to emit `.ll` tests, not run by lit directly.
- Risks/study notes: comments describe intentional sampling instead of full Cartesian explosion, so generated coverage is representative rather than exhaustive.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/cmpxchg.py`
- Purpose: manual generator for NVPTX `cmpxchg` tests across sizes, orderings, scopes, address spaces, and SM/PTX versions.
- Key symbols/config: `cmpxchg_func`, `cmpxchg_func_no_scope`, `TESTS`, ordering/scope/address-space sets, and three-slice generation logic.
- Dependencies/integration: Python stdlib; writes `cmpxchg-sm*.ll`.
- Risks/study notes: like `atomicrmw.py`, coverage is intentionally sliced to control test size; scope/address-space combinations are sampled rather than fully expanded.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/fence.py`
- Purpose: manual generator for NVPTX fence tests.
- Key symbols/config: `fence_func`, `run_statement`, `LLVM_SCOPES`, `SCOPE_LLVM_TO_PTX`, and `ORDERINGS`.
- Dependencies/integration: Python stdlib; produces `fence.ll`.
- Risks/study notes: includes cluster scope and per-SM/PTX verification, making it a compact reference for LLVM-to-PTX memory-scope mapping.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/ld-st-addrrspace.py`
- Purpose: self-generating lit test for NVPTX load/store lowering across types, volatility, and address spaces.
- Key symbols/config: `llvm_type_to_ptx_*` maps, `addrspace_id`, `gen_load_tests()`, and generic-pointer construction using `addrspacecast` or `select`.
- Dependencies/integration: Python script executed by lit (`RUN: %python %s > %t.ll`), then compiled/checked with `llc` and optionally `ptxas`.
- Risks/study notes: visible snippet only generates load tests; volatile-address-space rules are encoded explicitly and are important ABI/codegen constraints.

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/lit.local.cfg`
- Purpose: target-gates NVPTX codegen tests, treats `.py` as tests, and excludes manual generator scripts from discovery.
- Key symbols/config: `"NVPTX"` check, `config.suffixes.add(".py")`, and `config.excludes = ["fence.py", "cmpxchg.py", "atomicrmw.py"]`.
- Dependencies/integration: lit config for the NVPTX directory.
- Risks/study notes: exclusion list matters because some Python files are generators/manual tools while others like `ld-st-addrrspace.py` are executable tests.
