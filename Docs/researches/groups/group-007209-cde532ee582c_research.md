## `sources/llvm-project/llvm/tools/llvm-objdump/llvm-objdump.h`
- Public interface for `llvm-objdump` dumper implementations and shared CLI state. It centralizes global option variables, dumper factory functions, error/report helpers, and section / symbol printing entry points.
- Important symbols: `DebugFormat`, `ColorOutput`, the many `extern` option flags (`Disassemble`, `Relocations`, `SectionHeaders`, `TripleName`, etc.), `FoundSectionSet`, and base class `objdump::Dumper`. `Dumper` owns the target `ObjectFile`, a warning de-dup set, and virtual hooks like `printPrivateHeaders()`.
- Dependencies are LLVM object/disassembly/debug abstractions: `ObjectFile`, `Archive`, `MCDisassembler`, `MCSubtargetInfo`, `DIContext`, formatted streams. Factory functions split per object format: COFF, ELF, Mach-O, Wasm, XCOFF, DXContainer.
- Integration role: this header is the contract between command-line handling / main driver code and format-specific dumper implementations. Helpers like `ToolSectionFilter`, `createSymbolInfo`, `printRawData`, and `unwrapOrError` support most output paths.
- Risks / study notes: pervasive `extern` globals imply process-wide mutable state and make reuse/testing harder. `unwrapOrError` is intentionally fatal via `reportError`; callers must treat `Expected` failure as non-recoverable.

## `sources/llvm-project/llvm/tools/llvm-offload-binary/CMakeLists.txt`
- Build recipe for the `llvm-offload-binary` tool.
- Links only `BinaryFormat`, `Object`, and `Support`, matching the tool’s scope: packaging/extracting offload images rather than codegen.
- `add_llvm_tool_symlink(clang-offload-packager llvm-offload-binary)` preserves a legacy executable name.
- Dependency on `intrinsics_gen` is build-system standard LLVM tooling glue.
- Study note: the symlink plus source warning in the `.cpp` shows an active rename path from `clang-offload-packager` to `llvm-offload-binary`.

## `sources/llvm-project/llvm/tools/llvm-offload-binary/llvm-offload-binary.cpp`
- CLI utility for bundling multiple device images into LLVM’s offload binary container and extracting them back out. It supports both recursive extraction of nested offload binaries and archive creation from matched images.
- Important symbols: CLI opts `OutputFile`, `InputFile`, `DeviceImages`, `CreateArchive`; helpers `getImageArguments`, `writeFile`, `bundleImages`, `extractBinary`, `unbundleImages`; global `PackagerExecutable` for diagnostics.
- Dependencies: `llvm::object::OffloadBinary`, `ArchiveWriter`, `MemoryBuffer`, `FileOutputBuffer`, magic detection (`identify_magic`), archive writing, and path helpers. Image metadata is passed through string key/value pairs, with special handling for `file` and `kind`.
- Integration role: sits between frontends that emit device files and runtime/host embedding flows that need a single fat binary blob. Extraction logic also supports downstream inspection or reconstitution into static archives.
- Risks / study notes: repeated `file=` keys are flattened into comma-separated strings, so commas inside values would be ambiguous. Matching during extraction ignores `file` and compares other metadata literally; if multiple images match and `file` is given, only the last extracted image is written after a warning.

## `sources/llvm-project/llvm/tools/llvm-offload-wrapper/CMakeLists.txt`
- Build recipe for `llvm-offload-wrapper`.
- Links IR and offloading support layers: `BitWriter`, `Core`, `FrontendOffloading`, `Object`, `Option`, `Support`, `TargetParser`.
- `intrinsics_gen` dependency is required for LLVM IR/module emission infrastructure.
- Integration note: unlike `llvm-offload-binary`, this tool generates LLVM bitcode wrappers, so it needs `Core`/`BitWriter` rather than archive utilities.

## `sources/llvm-project/llvm/tools/llvm-offload-wrapper/llvm-offload-wrapper.cpp`
- Generates an LLVM IR/bitcode module that registers offload device binaries with the runtime. It wraps OpenMP, CUDA, HIP, and partially SYCL images into runtime-facing IR.
- Important symbols: CLI opts `Kind`, `OutputFile`, `InputFiles`, `TheTriple`; core routine `wrapImages`; `main` loads all buffers, validates kind/input count, and writes bitcode.
- Dependencies: `llvm::offloading::{wrapOpenMPBinaries, wrapCudaBinary, wrapHIPBinary, wrapSYCLBinaries, getOffloadEntryArray}`, `OffloadKind`, `LLVMContext`, `Module`, and `WriteBitcodeToFile`.
- Integration role: bridges raw device images and host-side linking by creating a wrapper module with the target triple set to the requested host triple.
- Risks / study notes: CUDA/HIP paths explicitly require a single input buffer. The CLI only exposes `openmp`, `cuda`, and `hip`, but the switch includes `OFK_SYCL`; that path is unreachable from visible option parsing.

## `sources/llvm-project/llvm/tools/llvm-opt-fuzzer/CMakeLists.txt`
- Build recipe for the optimization-pass fuzzer.
- Links a very broad LLVM surface: IR, passes, codegen, all targets, mutators, and fuzzer CLI support. This matches a fuzz target that both mutates bitcode and runs arbitrary pass pipelines with target-aware setup.
- `add_llvm_fuzzer` with `DUMMY_MAIN DummyOptFuzzer.cpp` supports both libFuzzer and a standalone harness.
- Study note: inclusion of `AllTargets*` and `TargetParser` means initialization and target-machine creation are part of the fuzzed execution path.

## `sources/llvm-project/llvm/tools/llvm-opt-fuzzer/DummyOptFuzzer.cpp`
- Minimal non-libFuzzer entry point for standalone runs and build/test sanity checks.
- Delegates entirely to `llvm::runFuzzerOnInputs`, passing the standard `LLVMFuzzerTestOneInput` and `LLVMFuzzerInitialize` hooks declared `extern "C"`.
- Dependency is just `llvm/FuzzMutate/FuzzerCLI.h`.
- Integration role: keeps the real fuzz logic in `llvm-opt-fuzzer.cpp` while allowing ordinary execution without linking libFuzzer.
- Risk: none significant; this is glue code only.

## `sources/llvm-project/llvm/tools/llvm-opt-fuzzer/llvm-opt-fuzzer.cpp`
- Main fuzz target for LLVM optimization pipelines. It parses mutated bitcode, normalizes target/data layout, runs a configured pass pipeline, and aborts on invalid post-pass IR.
- Important symbols: CLI opts `TargetTripleStr` and `PassPipeline`; globals `Mutator` and `TM`; `createOptMutator`; exported fuzzer hooks `LLVMFuzzerCustomMutator`, `LLVMFuzzerTestOneInput`, `LLVMFuzzerInitialize`; fatal handler `handleLLVMFatalError`.
- Dependencies: `IRMutator` strategies (`InjectorIRStrategy`, `InstDeleterIRStrategy`, `InstModificationIRStrategy`), `parseAndVerify`/`parseFuzzerCLOpts` from FuzzerCLI, target initialization, `PassBuilder`, and target-machine creation via `codegen::createTargetMachineForTriple`.
- Integration role: combines corpus mutation with pass-manager execution. The custom mutator aggressively filters out malformed or unverifiable outputs by reserializing and reparsing bitcode before returning it to the fuzzer.
- Risks / study notes: initialization requires both `-mtriple` and `-passes`; missing either exits immediately. The custom mutator returns `0` for invalid mutations, which protects corpus quality but may reduce exploration if verifier/parser gaps are large.

## `sources/llvm-project/llvm/tools/llvm-opt-report/CMakeLists.txt`
- Build recipe for `llvm-opt-report`.
- Links only `Demangle`, `Remarks`, and `Support`, matching a report generator that consumes optimization remark files rather than IR/object files.
- Integration note: no codegen or object dependencies, so this tool is purely analysis/reporting-side.

## `sources/llvm-project/llvm/tools/llvm-opt-report/OptReport.cpp`
- Converts optimization remarks into an annotated source listing. It aggregates inlining, unrolling, and vectorization remarks by file/line/function/column, then prints source with compact markers.
- Important symbols: CLI opts `InputFileName`, `OutputFileName`, `InputRelDir`, `Succinct`, `NoDemangle`, `ParserFormat`; aggregation structs `OptReportLocationItemInfo`, `OptReportLocationInfo`; `LocationInfoTy`; functions `readLocationInfo` and `writeReport`.
- Dependencies: `llvm::remarks` parser API, demangling, `MemoryBuffer`, `line_iterator`, `ElementCount`, and formatted/raw output. It understands remark arguments like `VectorizationFactor`, `InterleaveCount`, and `UnrollCount`.
- Integration role: post-processing tool for remark files emitted by LLVM/Clang optimization-report infrastructure. Output grouping by function context handles cases where the same source line participates in multiple optimization contexts.
- Risks / study notes: only pass names `"inline"`, `"loop-unroll"`, and `"loop-vectorize"` are recognized in visible code. The logic for grouped function contexts is subtle and depends on the nested `map` key ordering; changes to comparison operators affect output grouping and marker selection.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/BytesOutputStyle.cpp`
- Implements a byte-oriented dump mode for `llvm-pdbutil`, focused on raw MSF/PDB stream regions and selected DBI/TPI/module substreams.
- Important symbols: `StreamSpec`, `parseStreamSpec`, `parseStreamSpecs`, `BytesOutputStyle::dump`, `initializeTypes`, and dump helpers for blocks, bytes, stream data, name map, module symbol/line chunks, and type-index extraction.
- Dependencies: PDB native streams (`InfoStream`, `DbiStream`, `ModuleDebugStreamRef`, `TpiStream`), MSF layouts, `LazyRandomTypeCollection`, and `LinePrinter` formatting helpers.
- Integration role: low-level inspection path complementary to semantic dump modes. It is driven by global `opts::bytes::*` settings and shares utilities like `discoverStreamPurposes`.
- Risks / study notes: range validation is strict and returns errors for out-of-bounds block/byte ranges. `dumpModuleC13` can either show whole C13 regions or split individual subsections, which is useful when studying subsection framing.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/BytesOutputStyle.h`
- Declares the byte-dump output style implementation.
- Key members: cached `TpiTypes` / `IpiTypes`, `PDBFile &File`, `LinePrinter P`, `ExitOnError Err`, and discovered `StreamPurposes`.
- Integration role: concrete `OutputStyle` used by the main `llvm-pdbutil` driver for raw-byte reporting commands.
- Study note: `initializeTypes` returns a reference wrapped in `Expected`, enabling lazy setup of random-access type collections only when needed.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/CMakeLists.txt`
- Build recipe for `llvm-pdbutil`.
- Links PDB, MSF, CodeView, Object, YAML, and support layers, reflecting that the tool spans raw PDB parsing, semantic inspection, YAML import/export, and COFF object handling.
- Source list shows the tool is split into multiple output styles (`Bytes`, `Dump`, `Explain`, `YAML`, `Pretty*`) plus shared utilities.
- Integration note: this is a broad debugging/inspection utility, not a single-purpose tool.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/DumpOutputStyle.cpp`
- Main structured dump implementation for `llvm-pdbutil`, covering summaries, streams, modules, symbols, types, section maps, globals/publics, FPO data, and statistics.
- Important symbols: `DumpOutputStyle::dump` dispatch sequence; helpers like `dumpFileSummary`, `dumpStreamSummary`, `dumpTpiStream`, `dumpTypesFromObjectFile`, `dumpSymbolsFromGSI`; `StatCollection`; section-header loaders; symbol/type dump pipelines using `MinimalSymbolDumper` and `MinimalTypeDumpVisitor`.
- Dependencies: wide PDB/CodeView stack, `InputFile` abstraction for PDB vs COFF object modes, `TypeReferenceTracker`, `LinePrinter`, and global option namespaces `opts::dump::*`.
- Integration role: this is the central semantic reporting engine for `llvm-pdbutil`. It switches behavior based on whether the input is a full PDB or a COFF object with CodeView sections.
- Risks / study notes: a large amount of behavior is gated by global options and file-kind checks, so correctness depends on driver setup. Type dumping supports dependent-record expansion and forward-ref resolution, which makes output sensitive to hash-map availability and stream integrity.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/DumpOutputStyle.h`
- Declares the structured dump output style and its internal stats helper.
- Important symbols: `StatCollection` accumulates count/size by kind; `DumpOutputStyle` exposes many targeted dump routines and owns `InputFile`, optional `TypeReferenceTracker`, `LinePrinter`, and `StreamPurposes`.
- Integration role: concrete `OutputStyle` for the primary `dump` subcommand behavior of `llvm-pdbutil`.
- Study note: the interface explicitly separates PDB-only and object-file-only paths (`dumpTypesFromObjectFile`, `dumpModuleSymsForObj`, `dumpModuleSymsForPdb`), mirroring split backends in the implementation.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/ExplainOutputStyle.cpp`
- Implements an “explain this file offset” mode for PDB/MSF structures and raw DBI/PDB streams. It maps a byte offset to high-level structure ownership and, where possible, field meaning.
- Important symbols: `ExplainOutputStyle::dump`, `explainPdbFile`, `explainBinaryFile`, `explainPdbBlockStatus`, block classifiers (`isPdbSuperBlock`, `isPdbFpmBlock`, `getPdbBlockStreamIndex`), and per-stream explainers for `DbiStream` and `InfoStream`.
- Dependencies: `InputFile`, `PDBFile`, `MSFLayout`, `DbiStream`, `InfoStream`, `discoverStreamPurposes`, plus byte-stream wrappers for raw DBI/PDB stream explanation.
- Integration role: diagnostic aid for reverse engineering or corruption analysis. It connects low-level MSF placement with semantic stream/substream labels.
- Risks / study notes: explanation coverage is intentionally partial; many substreams use `dontExplain`. `toBinaryString` emits bits least-significant-first, which matters when interpreting FPM status output.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/ExplainOutputStyle.h`
- Declares the offset-explanation output style.
- Important members: `InputFile &File`, fixed `FileOffset`, and `LinePrinter P`; helpers distinguish PDB block classes and stream-relative offsets.
- Integration role: `OutputStyle` specialization for investigative offset queries.
- Study note: the header makes the two-level model explicit: first classify file/block ownership, then explain within DBI or PDB stream structure when supported.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/MinimalSymbolDumper.cpp`
- Implements a compact but detail-rich CodeView symbol dumper used by multiple `llvm-pdbutil` dump paths.
- Important symbols: many formatting helpers for flag enums/registers/machine types; `visitSymbolBegin/End`; `typeOrIdIndex`; and dozens of `visitKnownRecord` overloads for symbol record kinds such as `ProcSym`, `LocalSym`, `InlineSiteSym`, `FrameProcSym`, `PublicSym32`, and more.
- Dependencies: CodeView symbol/type record APIs, `LazyRandomTypeCollection`, `SymbolGroup` for string-table lookups, `LinePrinter`, and COFF formatting helpers.
- Integration role: shared visitor plugged into `CVSymbolVisitor` pipelines in PDB/global/object dump modes. It converts raw symbol records into stable textual summaries without owning traversal.
- Risks / study notes: output quality depends on seeing compile records that set `CompilationCPU`; otherwise it defaults to `X64`. Some inline annotation opcodes are documented here as only partially understood, which is useful context when interpreting unusual output.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/MinimalSymbolDumper.h`
- Declares the symbol visitor used for compact symbol dumps.
- Important design points: two constructors support with/without a `SymbolGroup`; `setSymbolGroup` allows reuse across modules; generated `visitKnownRecord` declarations come from `CodeViewSymbols.def`.
- Integration role: callback object inserted into CodeView visitor pipelines after `SymbolDeserializer`.
- Study note: it holds both ID and type collections because CodeView symbol records can reference either namespace.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/MinimalTypeDumper.cpp`
- Implements compact dumping for CodeView type streams and field/member records.
- Important symbols: formatting helpers for class/pointer/modifier/calling-convention/member attributes; `MinimalTypeDumpVisitor::visitTypeBegin/End`; `visitKnownRecord` overloads for `ClassRecord`, `UnionRecord`, `EnumRecord`, `ProcedureRecord`, `PointerRecord`, `FieldListRecord`, etc.; member-record handlers for bases, methods, fields, and enumerators.
- Dependencies: CodeView type visitation, `LazyRandomTypeCollection`, optional `TypeReferenceTracker`, optional `TpiStream` for forward-ref resolution and hash display, and `LinePrinter`.
- Integration role: backend for `DumpOutputStyle` type/ID printing, including object-file CodeView sections and PDB TPI/IPI streams.
- Risks / study notes: forward-reference labeling changes if `Stream->supportsTypeLookup()` and `DontResolveForwardRefs` allow lookup. Hash comparison in `visitTypeBegin` exposes mismatches between stored and recomputed hashes, which is valuable for corruption/debugging.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/MinimalTypeDumper.h`
- Declares the compact CodeView type visitor.
- Important members: formatting width, byte/hash toggles, `Types`, optional `RefTracker`, hash table metadata, current `TypeIndex`, and optional `TpiStream`.
- Integration role: reusable visitor for full-stream and partial-stream type dumping.
- Study note: generated declarations from `CodeViewTypes.def` keep the visitor aligned with LLVM’s record schema set.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/OutputStyle.h`
- Minimal abstract base for `llvm-pdbutil` output modes.
- Only contract is virtual `Error dump() = 0`.
- Integration role: common polymorphic interface implemented by bytes/dump/explain/yaml/pretty styles.
- Study note: intentionally tiny; all mode-specific state lives in concrete subclasses.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PdbYaml.cpp`
- YAML trait implementations for serializing/deserializing PDB/MSF structures used by `llvm-pdbutil`.
- Important symbols: `ScalarEnumerationTraits` for machine/version/feature enums; `MappingTraits` for `PdbObject`, `MSFHeaders`, `SuperBlock`, `CoffSectionHeader`, stream maps, PDB/DBI/TPI/publics structures, and module info.
- Dependencies: LLVM YAML support, PDB raw/native types, CodeView YAML record containers, COFF section structs, and `BumpPtrAllocator`-backed string storage from the corresponding data model.
- Integration role: bridges human-editable YAML and internal PDB-building/parsing structures. The `PdbDbiStream` mapping includes a `FakeHeader` workaround so register parsing can depend on machine type.
- Risks / study notes: many fields are `mapOptional`, so omitted YAML silently uses defaults. `CoffSectionHeader::toCoffSection()` truncates names to `COFF::NameSize`, matching binary format limits.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PdbYaml.h`
- Declares the YAML-facing data model for synthetic or exported PDB content.
- Important symbols: `yaml::MSFHeaders`, `CoffSectionHeader`, `StreamBlockList`, `NamedStreamMapping`, `PdbInfoStream`, `PdbModiStream`, `PdbDbiModuleInfo`, `PdbDbiStream`, `PdbTpiStream`, `PdbPublicsStream`, and root `PdbObject`.
- Dependencies: raw PDB/MSF/COFF types, CodeView YAML record wrappers, YAML trait macros.
- Integration role: schema layer consumed by YAML mapping code and presumably by YAML import/export modes elsewhere in `llvm-pdbutil`.
- Study note: `PdbObject` stores `StringRef`-heavy substructures alongside a `BumpPtrAllocator &`, so lifetime of parsed YAML strings is allocator-dependent.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyBuiltinDumper.cpp`
- Pretty-printer for builtin PDB type symbols.
- Important symbols: `BuiltinDumper::start` and `getTypeName`; it handles const/volatile qualifiers and maps `PDB_BuiltinType` plus byte length to C/C++-style names.
- Dependencies: `PDBSymbolTypeBuiltin`, `LinePrinter`, and color helpers.
- Integration role: low-level component used by richer pretty-print flows when a symbol’s type resolves to a builtin.
- Risks / study notes: some mappings are coarse or legacy-oriented, e.g. `Float` length other than 4 becomes `"double"`, and `BCD` maps to `"HRESULT"` in visible code.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyBuiltinDumper.h`
- Declares the pretty-printer for builtin types.
- Key API: constructor taking `LinePrinter &` and `start(const PDBSymbolTypeBuiltin &)`.
- Integration role: small `PDBSymDumper` specialization reused by higher-level pretty output.
- Study note: `getTypeName` is private and purely presentation-oriented.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyClassDefinitionDumper.cpp`
- Pretty-prints a class/struct/union definition summary plus layout/padding information.
- Important symbols: `start(const PDBSymbolTypeUDT&)`, `start(const ClassLayout&)`, `prettyPrintClassIntro`, `prettyPrintClassOutro`; it delegates interior layout rendering to `PrettyClassLayoutGraphicalDumper`.
- Dependencies: `ClassLayout`, UDT/base/function PDB symbols, padding math via `APFloat`, and global pretty options.
- Integration role: higher-level presentation layer for class inspection in `llvm-pdbutil`, combining declaration-like syntax with physical layout diagnostics.
- Risks / study notes: base-class printing skips indirect virtual bases in the intro list. Padding percentages are based on total class size, so very small types can show sensitive ratios.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyClassDefinitionDumper.h`
- Declares the class-definition pretty-printer.
- Important members: `LinePrinter &Printer` and `DumpedAnything` state used to manage trailing formatting.
- Integration role: `PDBSymDumper` specialization for UDT-centric output.
- Study note: overload on `ClassLayout` lets callers bypass symbol-to-layout construction if they already have a computed layout.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyClassLayoutGraphicalDumper.cpp`
- Renders graphical/structured class layout output, including padding regions, base classes, data members, nested UDT recursion, vtables, enums, typedefs, and member functions.
- Important symbols: constructor parameters `RecurseLevel`/`InitialOffset`; `start(const UDTLayoutBase&)`; `printPaddingRow`; `shouldRecurse`; `dump` overloads for base classes, data, vtables, enums, typedefs, functions.
- Dependencies: `UDTLayoutBase`/layout item hierarchy, other pretty dumpers (`VariableDumper`, `EnumDumper`, `TypedefDumper`, `FunctionDumper`), `BitVector` used-bytes map, and global pretty options.
- Integration role: engine behind class layout visualization, used by `PrettyClassDefinitionDumper`.
- Risks / study notes: padding detection relies on `usedBytes()` and current layout item offsets, so empty bases and zero-sized constructs need special handling. Function dumping is filtered by exclusion lists and compiler-generated flags.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyClassLayoutGraphicalDumper.h`
- Declares the graphical class-layout dumper.
- Important state: current layout item, recursion level, base offset, current absolute offset, and `DumpedAnything`.
- Integration role: reusable `PDBSymDumper` specialized for traversing `UDTLayoutBase` structures rather than arbitrary symbol trees.
- Study note: split dump overloads distinguish layout-backed symbol kinds from non-layout items that can still appear in class output.

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyCompilandDumper.cpp`
- Pretty-printer for compilands and their children, with optional source-line and child-symbol expansion.
- Important symbols: `start(const PDBSymbolCompiland&, CompilandDumpFlags)`, dump overloads for `PDBSymbolData`, `PDBSymbolFunc`, `PDBSymbolLabel`, `PDBSymbolThunk`, `PDBSymbolUsingNamespace`, and fallbacks for unknowns; it uses `shouldDumpSymLevel` and printer exclusion filters.
- Dependencies: PDB session/source-file/line APIs, symbol hierarchy classes, `PrettyFunctionDumper`, path/format helpers, and global pretty options.
- Integration role: user-facing summary view of a compiland’s contained code/data and source mapping information.
- Risks / study notes: zero-length functions are skipped; thunk formatting depends on thunk ordinal semantics, with incremental trampolines shown as source-to-target edges. Some child kinds (`CompilandDetails`, `CompilandEnv`, typedefs) are intentionally no-ops in visible code.
