## `sources/llvm-project/llvm/tools/llvm-readobj/MachODumper.cpp`
- Purpose: Mach-O-specific `ObjDumper` implementation for `llvm-readobj`; prints Mach headers, sections, relocations, symbols, stack maps, CG profiles, needed libraries, and selected load-command views.
- Key symbols/config: `MachODumper`; large `EnumEntry` tables for header/CPU/section/symbol decoding; POD helpers `MachOSection`, `MachOSegment`, `MachOSymbol`; 32/64-bit adapters `getSection`, `getSegment`, `getSymbol`; output gated by global `opts::*` flags and Mach-O-specific options.
- Integration, risks, study notes: depends on `MachOObjectFile`, `ScopedPrinter`, `BinaryStreamReader`, and `StackMapParser`; created by `createMachODumper`. `printDynamicSymbols()` is empty, `printUnwindInfo()` is explicitly unimplemented, `getMask()` has a TODO and trusts protection bits, and several load-command printers trust on-disk sizes/indices directly.

## `sources/llvm-project/llvm/tools/llvm-readobj/ObjDumper.cpp`
- Purpose: shared implementation for format-agnostic dumping helpers and warning deduplication.
- Key symbols/config: `ObjDumper` constructor installs a unique-warning handler; helpers include `printAsStringList`, `printFileSummary`, `getSectionRefsByNameOrIndex`, `printSectionsAsString`, `printSectionsAsHex`, `maybeDecompress`, and `printOffloading`.
- Integration, risks, study notes: depends on `ObjectFile`, `Archive`, `Decompressor`, `OffloadBundle`, and `ScopedPrinter`; subclasses reuse these helpers instead of reimplementing string/hex dumping. Section indexing is format-sensitive (ELF starts at 0, others at 1), and decompression/content issues are downgraded to warnings rather than hard failures.

## `sources/llvm-project/llvm/tools/llvm-readobj/ObjDumper.h`
- Purpose: defines the common dumper interface and symbol-sorting abstraction for all `llvm-readobj` backends.
- Key symbols/config: `SymbolComparator` chains comparison predicates by priority; `ObjDumper` exposes a wide virtual surface with default no-op methods for format-specific features; warning dedup state lives in `Warnings` and `WarningHandler`; factory functions construct format-specific dumpers.
- Integration, risks, study notes: this is the central contract consumed by `llvm-readobj.cpp`. Many capabilities are optional and default to no-op, so actual CLI coverage depends entirely on subclass overrides.

## `sources/llvm-project/llvm/tools/llvm-readobj/Opts.td`
- Purpose: TableGen source for `llvm-readobj` command-line options and aliases.
- Key symbols/config: helper classes `F`, `FF`, `BB`, `Eq`; grouped option families for ELF, Mach-O, COFF, and XCOFF; important flags include `--all`, `--headers`, `--sort-symbols`, `--string-dump`, `--hex-dump`, and format-specific `--macho-*`, `--codeview`, `--loader-section-*`.
- Integration, risks, study notes: generates `Opts.inc`, which the driver compiles into an `OptTable`. Help text and alias structure live here, but semantic interactions are enforced later in C++, so behavior can drift from the declarative help.

## `sources/llvm-project/llvm/tools/llvm-readobj/StackMapPrinter.h`
- Purpose: header-only pretty-printer for LLVM stack map sections after parsing.
- Key symbols/config: template `prettyPrintStackMap` prints functions, constants, records, locations, and live-outs using the generic `StackMapParserT` API and `ScopedPrinter`.
- Integration, risks, study notes: used by the Mach-O dumper after choosing parser endianness. It is pure formatting code and assumes the parser already validated structure and bounds.

## `sources/llvm-project/llvm/tools/llvm-readobj/WasmDumper.cpp`
- Purpose: WebAssembly-specific dumper for file headers, sections, relocations, and symbols.
- Key symbols/config: `EnumEntry` tables for wasm symbol/section/flag names; `WasmDumper`; `printSectionHeaders` special-cases custom/linking, data, and memory sections; reloc output is controlled by `opts::ExpandRelocs`.
- Integration, risks, study notes: depends on `WasmObjectFile` and `wasm` relocation/section data. `printUnwindInfo`, `printStackMap`, and dynamic symbols are unreachable/unimplemented, and the memory-section path prints `MaxPages` from `WasmSec.Offset` instead of the memory descriptor, which looks like a real bug.

## `sources/llvm-project/llvm/tools/llvm-readobj/Win64EHDumper.cpp`
- Purpose: parses and prints Win64 exception-handling metadata from COFF `.pdata` / unwind info.
- Key symbols/config: unwind enum tables, helpers like `getNumUsedSlots`, `getUnwindCodeTypeName`, `formatSymbol`, `resolveRelocation`, and `getSectionContaining`; `Dumper::printRuntimeFunction*` and `printUnwindInfo` implement the main rendering flow.
- Integration, risks, study notes: depends on `COFFObjectFile`, `Win64EH` structs, and a caller-supplied symbol resolver. Parsing is done with raw pointer casts into section contents, and some relocation-resolution failures are ignored, so malformed inputs can produce partial or misleading output.

## `sources/llvm-project/llvm/tools/llvm-readobj/Win64EHDumper.h`
- Purpose: declares the Win64 EH dumper and its callback-based resolution context.
- Key symbols/config: `Dumper`, nested `Context`, and `SymbolResolver`; private helpers mirror the runtime-function and unwind-code printing pipeline.
- Integration, risks, study notes: isolates Win64 EH logic from the main COFF dumper. The resolver callback is the key integration seam for mapping RVAs/relocations back to symbols.

## `sources/llvm-project/llvm/tools/llvm-readobj/WindowsResourceDumper.cpp`
- Purpose: dumps Windows `.res` resource entries and payloads.
- Key symbols/config: `stripUTF16` narrows UTF-16 strings; `Dumper::printData` iterates `ResourceEntryRef`; `printEntry` emits type/name metadata, versioning, flags, and raw data.
- Integration, risks, study notes: depends on `WindowsResource`, `ScopedPrinter`, and resource helpers from `llvm/Object/WindowsResource.h`. UTF-16 handling is intentionally lossy for non-Latin-1 characters, replacing them with `?`.

## `sources/llvm-project/llvm/tools/llvm-readobj/WindowsResourceDumper.h`
- Purpose: small interface wrapper for Windows resource dumping.
- Key symbols/config: `WindowsRes::Dumper` owns a `ScopedPrinter &` and `WindowsResource *`, exposing `printData()` and a private `printEntry`.
- Integration, risks, study notes: used by the main driver when `createBinary` yields a `WindowsResource` instead of a normal `ObjectFile`.

## `sources/llvm-project/llvm/tools/llvm-readobj/XCOFFDumper.cpp`
- Purpose: XCOFF-specific dumper covering file headers, auxiliary headers, sections, relocations, symbols, loader section data, exception section, string table, and import-file reporting.
- Key symbols/config: `XCOFFDumper`; many `EnumEntry` tables for storage classes, relocation types, aux-entry kinds, section flags, and CPU/lang IDs; heavy templating shares 32/64-bit logic and multiple aux-entry layouts.
- Integration, risks, study notes: depends on `XCOFFObjectFile`, demangling, and `ScopedPrinter`. Several features are still unimplemented or hard-fail (`printDynamicSymbols`, `printUnwindInfo`, `printStackMap`, and section-local reloc/symbol/data dumping via `report_fatal_error`), and much of the loader/aux parsing relies on pointer reinterpretation with only selective bounds checking.

## `sources/llvm-project/llvm/tools/llvm-readobj/llvm-readobj.cpp`
- Purpose: top-level `llvm-readobj` driver; parses options, creates the right dumper, and dispatches printing by object format and requested view.
- Key symbols/config: generated option table from `Opts.inc`, global `opts::*` state, `createDumper`, `dumpObject`, `dumpArchive`, `dumpMachOUniversalBinary`, `dumpInput`, and `createWriter`; symbol sorting is assembled through `SymbolComparator`.
- Integration, risks, study notes: this is the orchestration hub for all object/resource/archive types. Option post-processing (`--all`, `--headers`, JSON output, format-specific branches) is centralized here, and the Mach-O universal error path appears to call `takeError()` twice on the same `Expected`, which is a visible bug candidate.

## `sources/llvm-project/llvm/tools/llvm-readobj/llvm-readobj.h`
- Purpose: shared small header for `llvm-readobj` globals and helpers.
- Key symbols/config: `reportError`, `reportWarning`, `unwrapOrError`, exported `opts` globals, and enum-entry macros used to build printer lookup tables.
- Integration, risks, study notes: widely included by dumper implementations. `unwrapOrError` exits on failure, so callers trade recoverability for concise code.

## `sources/llvm-project/llvm/tools/llvm-readtapi/CMakeLists.txt`
- Purpose: build definition for `llvm-readtapi`.
- Key symbols/config: links `BinaryFormat`, `Object`, `Support`, `Option`, `TextAPI`, and `TextAPIBinaryReader`; generates `TapiOpts.inc` from `TapiOpts.td`; builds `llvm-readtapi.cpp` and `DiffEngine.cpp`; optional `readtapi` symlink.
- Integration, risks, study notes: shows the tool is a thin driver over TextAPI libraries with generated option parsing; no extra support libraries are declared here.

## `sources/llvm-project/llvm/tools/llvm-readtapi/DiffEngine.cpp`
- Purpose: implements structural comparison and pretty-printing of differences between TAPI/interface files.
- Key symbols/config: `DiffScalarVal::print` specializations, `SymScalar` formatting helpers, overloaded `getSingleAttrDiff` / `findAndAddDiff` / `recordDifferences`, and `DiffEngine::{findDifferences,printDifferences,compareFiles}`.
- Integration, risks, study notes: depends on `InterfaceFile`, `Symbol`, `Target`, and RTTI-style diff nodes from the header. Comparison is mostly semantic but still order-sensitive for some collections, and nested inline-document printing resets indentation rather than composing it.

## `sources/llvm-project/llvm/tools/llvm-readtapi/DiffEngine.h`
- Purpose: defines the diff data model and `DiffEngine` API for TAPI comparison.
- Key symbols/config: enums `InterfaceInputOrder` and `DiffAttrKind`; base `AttributeDiff`; payload types `DiffOutput`, `DiffScalarVal`, `SymScalar`, `DiffStrVec`, `DiffSymVec`, and `InlineDoc`; `DiffEngine` stores LHS/RHS `InterfaceFile *`.
- Integration, risks, study notes: this file explains the RTTI scheme used by the implementation; understanding `Kind` tags and per-target vector nodes makes the `.cpp` much easier to follow.

## `sources/llvm-project/llvm/tools/llvm-readtapi/TapiOpts.td`
- Purpose: TableGen schema for `llvm-readtapi` CLI options.
- Key symbols/config: action-group commands `compare`, `merge`, `extract`, `remove`, `stubify`; generic I/O flags like `-o`, `--filetype`, `--arch`, `--compact`; stubify flags `--delete-input`, `--delete-private-libraries`, `-t`; compare flag `--ignore-arch`.
- Integration, risks, study notes: compiled into `TapiOpts.inc` by CMake. The action-group structure matches the driver’s “exactly one top-level action” enforcement.

## `sources/llvm-project/llvm/tools/llvm-readtapi/llvm-readtapi.cpp`
- Purpose: main driver for reading, writing, comparing, merging, extracting, removing, and stubifying TAPI/interface files.
- Key symbols/config: generated `TapiOpts.inc` option table, `Context`/`StubOptions`/`CompareOptions`, `getInterfaceFile`, `handleCompareAction`, `handleWriteAction`, `handleMergeAction`, `handleSingleFileAction`, and directory-aware `stubifyDirectory`.
- Integration, risks, study notes: depends on TextAPI readers/writers, dylib reader, filesystem utilities, and `DiffEngine`. The stubify path performs destructive filesystem changes, Windows cannot `readlink`, and several error strings are manually assembled, so operational safety depends on careful CLI use.

## `sources/llvm-project/llvm/tools/llvm-reduce/CMakeLists.txt`
- Purpose: build definition for `llvm-reduce`.
- Key symbols/config: links a broad LLVM stack spanning IR, codegen, MIR parsing, passes, MC, and target support; builds the main driver plus many `deltas/*.cpp`; depends on `intrinsics_gen`.
- Integration, risks, study notes: the component list makes clear that `llvm-reduce` supports both IR and MIR reduction workflows, not just textual IR shrinking.

## `sources/llvm-project/llvm/tools/llvm-reduce/DeltaManager.cpp`
- Purpose: schedules and repeatedly runs delta passes until complexity stops improving.
- Key symbols/config: CLI options `-delta-passes` and `-skip-delta-passes`; pass arrays `IR_Passes` and `MIR_Passes` are generated from `DeltaPasses.def`; helpers include `runAllDeltaPasses`, `runDeltaPassName`, `collectPassNames`, `handlePassList`, and public `runDeltaPasses`.
- Integration, risks, study notes: depends on `TestRunner`, `DeltaPass`, and many concrete reducer entry points. Pass names are validated eagerly, MIR/IR mode is selected from `Tester.getProgram().isMIR()`, and execution order is defined by the generated arrays.

## `sources/llvm-project/llvm/tools/llvm-reduce/DeltaManager.h`
- Purpose: declares the public scheduling API for delta reduction passes.
- Key symbols/config: `printDeltaPasses(raw_ostream&)` and `runDeltaPasses(TestRunner&, int)`.
- Integration, risks, study notes: intentionally small; the real scheduling policy lives in the `.cpp`, so this is primarily a dependency boundary.

## `sources/llvm-project/llvm/tools/llvm-reduce/DeltaPass.h`
- Purpose: defines the descriptor for one reducer pass.
- Key symbols/config: `struct DeltaPass` stores a stable pass name, a reducer entry function `void (*)(Oracle &, ReducerWorkItem &)`, and a human-readable description.
- Integration, risks, study notes: this is the glue type used by `DeltaManager` and the macro-generated pass registries; the function-pointer signature shows every pass is driven by an `Oracle` and mutates a `ReducerWorkItem`.

## `sources/llvm-project/llvm/tools/llvm-reduce/DeltaPasses.def`
- Purpose: declarative registry of all IR and MIR delta passes.
- Key symbols/config: macro lists `DELTA_PASS_IR` and `DELTA_PASS_MIR`; entries bind user-facing pass names to reducer functions and short descriptions.
- Integration, risks, study notes: included multiple times with different macro definitions to build pass arrays. Ordering here is execution ordering in `DeltaManager.cpp`, so edits affect default reduction strategy as well as availability.
