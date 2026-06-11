## `sources/llvm-project/llvm/tools/llvm-profgen/ProfileGenerator.cpp`
- Purpose: implements sample-profile construction for `llvm-profgen`, covering both context-insensitive (`ProfileGenerator`) and context-sensitive (`CSProfileGenerator`) generation from raw counters or imported LLVM sample profiles.
- Important configuration: many `cl::opt` flags shape output and normalization, notably `--format`, `--use-md5`, `--populate-profile-symbol-list`, `--fill-zero-for-all-funcs`, `--compress-recursion`, `--trim-cold-profile`, `--mark-all-context-preinlined`, `--csprof-merge-cold-context`, `--csprof-max-cold-context-depth`, `--csprof-max-context-depth`, density knobs, `--update-total-samples`, `--gen-cs-nested-profile`, and `--infer-missing-frames`.
- Important symbols: `ProfileGeneratorBase::create`, `write`, `findDisjointRanges`, `updateBodySamplesforFunctionProfile`, `collectProfiledFunctions`, `calculateDensity`; `ProfileGenerator::{generateProfile, generateLineNumBasedProfile, generateProbeBasedProfile, preprocessRangeCounter}`; `CSProfileGenerator::{generateProfile, populateInferredFunctionSamples, convertToProfileMap, postProcessProfiles, getContextNodeForLeafProbe}`.
- Core logic: range counters are converted into disjoint inclusive ranges, then mapped either to line locations or pseudo probes; call branches become called-target samples and head samples; CS mode builds a context trie first, then converts it to `SampleProfileMap`.
- Dependencies: heavily depends on `ProfiledBinary` for address-to-function/probe/context lookup, on `PerfReader` data types (`RangeSample`, `BranchSample`, `ContextSampleCounterMap`), and on LLVM sample-profile APIs such as `FunctionSamples`, `SampleProfileWriter`, `SampleProfileSummaryBuilder`, `SampleContextTracker`.
- Integration role: this is the main transformation layer between parsed profiling events and serialized `.prof` output; `llvm-profgen.cpp` creates one of these generators and then calls `generateProfile()` and `write()`.
- Risks: `findDisjointRanges` is subtle and uses inclusive endpoints plus zero-range tracking; off-by-one behavior around `Address - 1` / `Address + 1` is critical. Count semantics differ between line-based and probe-based profiles, and `UpdateTotalSamples` can materially change hotness. Ambiguous canonicalized names (`__cxx_global_var_init`, `__tls_init`) are intentionally filtered to avoid false matches.
- Study notes: pay attention to the split between “body samples”, “total samples”, “head samples”, and “called target samples”; CS mode also mixes trie-time mutation with later destructive `convertToProfileMap()`, so lifetime and one-shot conversion assumptions matter.

## `sources/llvm-project/llvm/tools/llvm-profgen/ProfileGenerator.h`
- Purpose: declares the profile generation abstraction and the two concrete generators.
- Important symbols: `ProfileGeneratorBase` owns shared utilities and profile output state; `ProfileGenerator` handles flat profiles; `CSProfileGenerator` adds context trimming and recursion compression, plus trie-backed CS assembly.
- Key API points: `create(...)` chooses CS vs non-CS implementation; `generateProfile()` is the primary virtual entry point; static helpers `getDuplicationFactor` and `getBaseDiscriminator` centralize discriminator interpretation under `UseFSDiscriminator`.
- Template logic: `CSProfileGenerator::trimContext` truncates to the last `K` frames; `compressRecursionContext` performs in-place deduplication of adjacent repeated context sequences up to `MaxCompressionSize`.
- Dependencies: includes `CSPreInliner.h`, `PerfReader.h`, `ProfiledBinary.h`, `SampleProfWriter.h`, and `SampleContextTracker`, so the generator layer is tightly coupled to both raw trace structures and LLVM sample-profile internals.
- Integration role: this header defines the contract used by `llvm-profgen.cpp` and the cross-cutting utility surface used by `ProfiledBinary.cpp` for discriminator/context normalization.
- Risks: constructors mix `const ContextSampleCounterMap *`, moved `SampleProfileMap`, and trie initialization paths; misuse could leave state partially populated. The recursion-compression template is complex and easy to regress if altered.
- Study notes: the protected `ProfileMap`, thresholds, and `Summary` live in the base class even for CS generation, but CS first materializes data in `ContextTracker`/`FSamplesList` and only later populates `ProfileMap`.

## `sources/llvm-project/llvm/tools/llvm-profgen/ProfiledBinary.cpp`
- Purpose: loads binaries plus debug/probe metadata, disassembles code, builds address maps, symbolization helpers, function-range tables, probe decoding state, and context-size tracking used during profile generation.
- Important configuration: CLI flags here affect binary decoding and diagnostics, including `--show-disassembly-only`, `--show-source-locations`, `--load-function-from-symbol`, `--show-canonical-fname`, `--show-pseudo-probe`, `--use-dwarf-correlation`, `--dwp`, `--disassemble-functions`, and `--kernel`.
- Important symbols: `ProfiledBinary::load`, `checkPseudoProbe`, `decodePseudoProbe`, `disassemble`, `loadSymbolsFromDWARF`, `loadSymbolsFromSymtab`, `symbolize`, `computeInlinedContextSizeForFunc`, `loadSymbolsFromPseudoProbe`; helper types `BinarySizeContextTracker` and `InstructionPointer` are implemented here too.
- Core logic: `load()` opens ELF/COFF, determines preferred load addresses, imports DWARF and optionally symtab function ranges, optionally enables pseudo probes, disassembles executable text, infers prolog/epilog addresses, and records control-transfer structure for later unwinding/inference.
- Probe path: `decodePseudoProbe` filters probe data to profiled or requested functions, builds GUID/function-desc and address-to-probe maps, and optionally prepares top-level inline trees for post-inline size tracking.
- Symbolization path: `symbolize()` uses `LLVMSymbolizer` inline stacks and normalizes to `SampleContextFrameVector`; `getExpandedContext()` additionally compresses recursion and trims depth to align with CS profile keying.
- Dependencies: uses LLVM object-file, DWARF, PDB, MC disassembler, target registry, symbolizer, pseudo-probe, and profile APIs; interacts with `MissingFrameInferrer` and `ProfileGeneratorBase` for missing-frame recovery and discriminator normalization.
- Integration role: this file is the binary-analysis backbone for `llvm-profgen`; all address-based sample attribution flows through structures built here.
- Risks: correctness depends on matching DWARF, symtab, and pseudo-probe names/ranges; mismatches are common enough to have dedicated warning and fallback machinery. Address canonicalization for shared objects, non-text mmaps, and PIE/COFF layouts is easy to get wrong. Disassembly failures are tracked but partially tolerated via invalid-instruction ranges.
- Study notes: there are two separate “context” mechanisms here: symbolizer-derived source/inlining context and pseudo-probe-derived inline context. They converge into the same `SampleContextFrameVector` abstraction but have different fidelity and failure modes.

## `sources/llvm-project/llvm/tools/llvm-profgen/ProfiledBinary.h`
- Purpose: declares the binary-decoding and symbolization state used by `llvm-profgen`.
- Important symbols: `InstructionPointer`, `BinaryFunction`, `FuncRange`, `PrologEpilogTracker`, `BinarySizeContextTracker`, `MMapEvent`, and the central `ProfiledBinary` class.
- Data model: `BinaryFunctions` maps function names to possibly split address ranges; `StartAddrToFuncRangeMap` indexes range starts; `AddressToLocStackMap`, `AddressToInstSizeMap`, and `CodeAddressVec` support fast address-to-context and instruction traversal.
- Exposed queries: function/range lookup (`findFuncRange`, `getRanges`, `getBinaryFunction`), control-flow predicates (`addressIsCall`, `addressIsBranchTarget`, `rangeCrossUncondBranch`), context lookup (`getFrameLocationStack`, `getCachedFrameLocationStack`, `getExpandedContext`), probe accessors, and non-text mmap canonicalization.
- Dependencies: pulls in `CallContext.h`, DWARF, MC disassembly, pseudo-probe, object/build-ID, sample-profile, and `SampleContextTracker` types; it is effectively the ABI surface between binary decoding and profile generation.
- Integration role: generators and readers depend on this header to turn raw addresses into symbolized/probed call contexts and to inspect profiled functions.
- Risks: many getters expose mutable or pointer-backed structures with lifetime tied to the `ProfiledBinary` instance; string ownership is maintained via `NameStrings`, so callers must not outlive the binary. Address range semantics are mixed inclusive/exclusive depending on API and require care.
- Study notes: `usePseudoProbes()`, `useFSDiscriminator()`, `getTrackFuncContextSize()`, and `findPseudoProbeName()` are key feature toggles for understanding which attribution path will be active.

## `sources/llvm-project/llvm/tools/llvm-profgen/llvm-profgen.cpp`
- Purpose: CLI entrypoint for the sample-PGO profile generation tool.
- Important configuration: defines major input flags `--perfscript`, `--perfdata`, `--unsymbolized-profile`, `--llvm-sample-profile`, `--binary`, `--pid`, `--debug-binary`, `--data-access-perftrace`, `--etm`, `--etm-trace-id`, and `--target-triple`.
- Important symbols: `validateCommandLine()` enforces one input source and flag combinations; `getInputFile()` chooses the runtime input format; `main()` wires together target initialization, binary loading, reader selection, generator creation, generation, and writing.
- Dependencies: uses `PerfReader`, `ETMReader`, `ProfiledBinary`, `ProfileGenerator`, LLVM command-line/init/target APIs, and `SampleProfileReader` for imported sample profiles.
- Integration role: orchestration only; all heavy work is delegated to `ProfiledBinary`, readers, and generators.
- Risks: option validation is centralized here, so unsupported combinations can only be understood by reading this file. Data-access perf traces are explicitly rejected for CS or pseudo-probe flows.
- Study notes: the two top-level execution modes are “import/transform existing LLVM sample profile” and “parse raw trace input then generate profile”; `SkipSymbolization` short-circuits after reading/parsing raw inputs.

## `sources/llvm-project/llvm/tools/llvm-rc/CMakeLists.txt`
- Purpose: build definition for the `llvm-rc` tool and its `llvm-windres`/`windres` symlinks.
- Important configuration: links against `Object`, `Option`, `Support`, and `TargetParser`; generates option parser tables from `Opts.td` and `WindresOpts.td`.
- Important symbols/config: `add_public_tablegen_target(RcOptsTableGen)` and `WindresOptsTableGen`; `add_llvm_tool(llvm-rc ...)` builds from `llvm-rc.cpp`, `ResourceFileWriter.cpp`, `ResourceScriptCppFilter.cpp`, `ResourceScriptParser.cpp`, `ResourceScriptStmt.cpp`, and `ResourceScriptToken.cpp`.
- Dependencies: depends on LLVM TableGen-generated option parsers and the standard LLVM tool build macros.
- Integration role: establishes that `ResourceFileWriter` and the CPP filter are core production objects of the `llvm-rc` executable.
- Risks: generated option headers are build-time dependencies; missing TableGen outputs would break compilation rather than runtime.
- Study notes: `GENERATE_DRIVER` indicates standard LLVM driver wiring; no tests or extra libs are declared in this snippet.

## `sources/llvm-project/llvm/tools/llvm-rc/Opts.td`
- Purpose: declarative option schema for `llvm-rc`.
- Important symbols: helper classes `S`, `JS`, `F` plus undocumented variants define Windows-style `/` or `-` prefixed options. User-facing defs include `fileout`, `define`, `undef`, `lang_id`, `lang_name`, `includepath`, `noinclude`, `add_null`, `dupid_nowarn`, `verbose`, `help`, `codepage`, `dry_run`, `no_preprocess`, and hidden `###`.
- Compatibility behavior: many unsupported-but-accepted switches (`NOLOGO`, `R`, `SL`, `W`, `FM`, `Q`, `G`, `GN`, `G1`, `G2`) are parsed only to preserve compatibility with Microsoft `rc.exe`.
- Dependencies: includes LLVM option TableGen definitions from `llvm/Option/OptParser.td`.
- Integration role: feeds the option parser codegen consumed by `llvm-rc`.
- Risks: semantic support is not guaranteed by presence in this file; some options are parse-only placeholders.
- Study notes: the `/` vs `-` dual-prefix behavior is encoded directly in the option classes, which is important for Windows tool compatibility.

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceFileWriter.cpp`
- Purpose: serializes parsed RC resources into Windows `.res` binary format using a visitor over resource AST nodes.
- Important symbols: `ContextKeeper` saves/restores resource-local state; string/number validation helpers (`checkNumberFits`, `checkSignedNumberFits`, `processString`); `ResourceFileWriter::writeResource` emits common resource headers and body; many `visit*` / `write*Body` methods implement per-resource encodings.
- String handling: `processString` strips quotes, applies codepage conversion (`CpUtf8`, `CpWin1252`, ASCII-only fallback), handles RC-specific escapes, and supports three null-handling modes. This is central to correctness across menus, string tables, and user-defined resources.
- Resource coverage visible here: null resources, accelerators, bitmaps, icons/cursors and their group resources, dialogs and controls, HTML, menus/MENUEX, string tables, user-defined resources, and VERSIONINFO blocks/values.
- Dependencies: uses `llvm/Object/WindowsResource.h`, endian helpers, `MemoryBuffer`, filesystem/path/process utilities, and RC AST types such as `RCResource`, `Control`, `MenuDefinition`, `VersionInfoBlock`, `StringTableResource`.
- Integration role: this is the binary backend of `llvm-rc`; parser-produced AST and statement objects are lowered here into exact `.res` layout.
- Risks: many format rules are encoded manually, including alignment, mixed 16/32-bit fields, signed-vs-unsigned checks, icon/cursor special cases, and RC-compatible string escape quirks. Small mistakes here become binary-format incompatibilities rather than obvious compile errors.
- Study notes: `writeResource` is the common framing routine worth understanding first; after that, study `processString`, dialog/control emission, string-table bundling, and VERSIONINFO emission, since they embed the most policy.

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceFileWriter.h`
- Purpose: declares the visitor-based `.res` serializer and its persistent writer state.
- Important symbols: `WriterParams` carries include paths, INCLUDE suppression, input-file path, and codepage; `ResourceFileWriter` exposes visitor overrides plus `dumpAllStringTables`.
- State model: `ObjectData` stores resource-local/default attributes such as language, version, styles, caption, font, class, and menu; `StringTableInfo` groups strings into 16-entry bundles keyed by `(bundle id, language)`.
- Important helpers declared: `writeResource`, resource-specific `write*Body` methods, `writeCString`, `writeIntOrString`, `writeRCInt`, `appendFile`, `padStream`, and `loadFile`.
- Dependencies: tied to `ResourceScriptStmt.h` and `ResourceVisitor.h`, so it sits directly on top of the RC AST/visitor design.
- Integration role: defines the main serialization interface used by the rest of `llvm-rc`.
- Risks: writer behavior depends on mutable `ObjectData` and `AppendNull`; callers must use visits in the correct order and flush string tables separately via `dumpAllStringTables()`.
- Study notes: the separation between immediate resource emission and deferred STRINGTABLE bundle emission is the main lifecycle detail in this header.

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptCppFilter.cpp`
- Purpose: strips preprocessor directives and suppresses content originating from `.h` or `.c` files in preprocessed RC input.
- Important symbols: internal `Filter` class with `run()`, `parseLine()`, and `streamEof()`; public entrypoint `filterCppOutput(StringRef)`.
- Core logic: scans line by line, removes all preprocessor-marker lines, tracks current output mode from `#line` / `#` filename markers, and suppresses ordinary lines when the current source file extension is `h` or `c`.
- Dependencies: only needs `StringExtras` and basic LLVM string utilities.
- Integration role: preprocessing sanitation step for `llvm-rc`, preventing C declarations leaked from headers from reaching the RC parser.
- Risks: behavior depends on preprocessor line-marker shape and filename extension only; unusual markers or embedded quotes may not behave like all preprocessors. It also deliberately discards directive lines entirely.
- Study notes: the extension-based suppression is intentionally heuristic and modeled after `rc.exe` behavior described in comments.

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceScriptCppFilter.h`
- Purpose: declares the preprocessing-output filter interface for RC input sanitation.
- Important symbols: single function `std::string filterCppOutput(StringRef Input)`.
- Dependencies: lightweight header over `llvm::StringRef` and `<string>`.
- Integration role: narrow API boundary between the RC preprocessing stage and parser input.
- Risks: none visible in the header beyond ownership/copy cost implied by returning a fresh `std::string`.
- Study notes: documentation is important here: it explicitly says the filter removes both preprocessor directives and content from `*.h`/`*.c` files, which explains the aggressive behavior seen in the implementation.
