## `sources/llvm-project/llvm/tools/llvm-objdump/MachODump.h`
- Purpose: Mach-O-specific public surface for `llvm-objdump`, covering option parsing, Mach-O input dispatch, dSYM lookup, relocation string formatting, and printers for headers, load commands, unwind info, dyld tables, and export/rebase/bind views.
- Important symbols: `parseMachOOptions`, `parseInputMachO(...)`, `getMachODSymObject`, `getMachORelocationValueString`, `FunctionStartsMode`, plus many `extern` globals (`Bind`, `DyldInfo`, `UniversalHeaders`, `ArchFlags`, `DisSymName`, `FunctionStartsType`) that act as cross-file runtime configuration.
- Dependencies: LLVM option parsing (`llvm::opt::InputArgList`), object model types (`MachOObjectFile`, `MachOUniversalBinary`, `RelocationRef`, `Binary`), and `MemoryBuffer` ownership for dSYM side-loading.
- Integration role: included by `llvm-objdump.cpp`; that file sets/reads these globals, routes Mach-O-only CLI modes through `parseInputMachO`, and invokes the printers after generic dumping.
- Risks: heavy use of mutable global state makes ordering and reuse delicate; the header exposes many toggles without encapsulation, so mode interactions are enforced elsewhere rather than at the API boundary.
- Study notes: treat this as the Mach-O subsystem boundary; implementation details live elsewhere, but this file shows which operations are first-class and which CLI flags materially affect Mach-O behavior.

## `sources/llvm-project/llvm/tools/llvm-objdump/ObjdumpOptID.h`
- Purpose: defines the `ObjdumpOptID` enum used by LLVM’s generated option table machinery.
- Important symbols: `enum ObjdumpOptID`, `OBJDUMP_INVALID`, and macro expansion from `ObjdumpOpts.inc`.
- Dependencies: `llvm/Option/OptTable.h` and the generated `.inc` file derived from `ObjdumpOpts.td`.
- Integration role: `llvm-objdump.cpp` uses these IDs for parsing (`InputArgs.hasArg(...)`, `getLastArg(...)`) and for generated table construction.
- Risks: this header is mechanically tied to `ObjdumpOpts.inc`; enum stability depends on TableGen output order.
- Study notes: the real source of truth for flags is `ObjdumpOpts.td`; this header is the typed bridge into C++.

## `sources/llvm-project/llvm/tools/llvm-objdump/ObjdumpOpts.td`
- Purpose: TableGen specification for `llvm-objdump` CLI options, aliases, help text, grouped Mach-O flags, and value constraints.
- Important configuration: general dump controls (`--disassemble`, `--reloc`, `--syms`, `--section`, `--source`, `--line-numbers`), debug/source rendering (`--debug-vars`, `--debug-inlined-funcs`, `--debug-indent`), offloading (`--offloading`), build-id/debuginfod lookup, target selection (`--arch-name`, `--triple`, `--mcpu`, `--mattr`), and Mach-O options in `grp_mach_o`.
- Reusable TableGen helpers: `multiclass B` builds `--foo` / `--no-foo` pairs; `multiclass Eq` supports `--name value` and `--name=value`.
- Dependencies: `llvm/Option/OptParser.td`; generates `ObjdumpOpts.inc`, which feeds both the string tables and option metadata in `llvm-objdump.cpp`.
- Integration role: directly determines accepted spelling, aliases, hidden flags, metavar/help text, and value validation hooks visible in `parseObjdumpOptions`.
- Risks: semantics are sometimes only documented in help text, not enforced here; some implications are implemented in C++ afterward (`--source` implies disassembly, `--pretty-pgo-analysis-map` depends on `--symbolize-operands`).
- Study notes: read this alongside `parseObjdumpOptions`; `.td` defines syntax, C++ defines behavior.

## `sources/llvm-project/llvm/tools/llvm-objdump/OffloadDump.cpp`
- Purpose: implements dumping/extraction of LLVM offloading containers and bundled fat binaries for `--offloading`.
- Important symbols: `getImageName`, `printOffloadBinaryMetadata`, recursive `printBinary`, public entry points `dumpOffloadBinary`, `dumpOffloadBundleFatBinary`, and `dumpOffloadSections`.
- Dependencies: offload object support (`llvm/Object/OffloadBinary.h`, `OffloadBundle.h`), magic sniffing (`identify_magic`), and generic objdump diagnostics (`reportWarning`, `reportError`).
- Integration role: `llvm-objdump.cpp` calls `dumpOffloadBinary(*O, ArchName)` for object files and `dumpOffloadSections(*OB)` when the input itself is an `OffloadBinary`.
- Risks: `dumpOffloadBundleFatBinary` appears to invert its arch filter: `if (!ArchName.empty() && Entry.ID.find(ArchName) != std::string::npos) continue;` skips matching entries even though the comment says only matching entries should be dumped. Nested offload parsing also assumes magic implies at least one inner binary and asserts on violation.
- Study notes: there are two distinct paths here: metadata printing for embedded offload binaries, and code-object extraction from clang-offload-bundler fatbins into standalone files named `<source>.<bundle>.<entry>`.

## `sources/llvm-project/llvm/tools/llvm-objdump/OffloadDump.h`
- Purpose: header for offloading dump entry points.
- Important symbols: `dumpOffloadSections`, `dumpOffloadBinary`, `dumpOffloadBundleFatBinary`.
- Dependencies: `ObjectFile`, `OffloadBinary`, `OffloadBundle`.
- Integration role: consumed by `llvm-objdump.cpp` and implemented in `OffloadDump.cpp`; keeps offloading support isolated from the main driver.
- Risks: narrow API surface means filtering/policy is pushed into implementation; callers only choose an object plus optional `ArchName`.
- Study notes: useful as the top-level map of offloading features supported by this tool.

## `sources/llvm-project/llvm/tools/llvm-objdump/OtoolOpts.td`
- Purpose: TableGen option spec for the `llvm-otool` compatibility frontend.
- Important configuration: short Mach-O-centric flags like `-a`, `-arch`, `-C`, `-d`, `-D`, `-G`, `-h`, `-I`, `-l`, `-L`, `-o`, `-p`, `-P`, `-r`, `-s`, `-t`, `-v`, `-V`, `-x`, `-X`, plus `-chained_fixups` and `-dyld_info`.
- Special handling: obsolete/unsupported flags are grouped under `grp_obsolete` with hidden help text; `llvm-objdump.cpp` emits warnings when those are seen.
- Dependencies: `llvm/Option/OptParser.td`; generates `OtoolOpts.inc`.
- Integration role: paired with `parseOtoolOptions` in `llvm-objdump.cpp`, where these terse flags are translated into the shared Mach-O globals defined via `MachODump.h`.
- Risks: many classic `otool` behaviors are explicitly not implemented; compatibility is partial and policy-heavy in the parser.
- Study notes: this file is syntax-only; the semantic mapping to objdump internals is centralized in `parseOtoolOptions`.

## `sources/llvm-project/llvm/tools/llvm-objdump/SourcePrinter.cpp`
- Purpose: implements source interleaving and DWARF live-range annotations beside disassembly.
- Important symbols: `InlinedFunction`, `LiveVariable`, and `LiveElementPrinter` methods for range tracking (`addCompileUnit`, `update`, `printBetweenInsts`, `printAfterInst`, `printBoundaryLine`), plus `SourcePrinter::{printSourceLine, printLines, printSources, getLine, cacheSource}`.
- Dependencies: DWARF DIE/location APIs, compact DWARF expression rendering, demangling, `LLVMSymbolizer`, formatted/raw output streams, and global objdump toggles (`Demangle`, `DbgVariables`, `DbgInlinedFunctions`, `DbgIndent`, `Prefix`, `PrefixStrip`, `PrintLines`, `PrintSource`).
- Integration role: `llvm-objdump.cpp` creates one `SourcePrinter` per dump and one `LiveElementPrinter` per disassembly session; pretty-printers invoke them before/after instructions to show line info, source text, variable locations, and inline function boundaries.
- Risks: stateful column assignment is complex and sensitive to update ordering; missing or malformed DWARF is tolerated with warnings, but partially valid data may still produce sparse output. File caching uses source paths from debug info and can warn repeatedly per missing file only once thanks to `MissingSources`.
- Study notes: the core model is “live element ranges by address.” `update()` advances liveness per instruction, while `printBetweenInsts()` emits labels/expressions for newly live elements.

## `sources/llvm-project/llvm/tools/llvm-objdump/SourcePrinter.h`
- Purpose: declares the data structures used to render source lines and DWARF liveness alongside disassembly.
- Important symbols: abstract `LiveElement`, concrete `InlinedFunction` and `LiveVariable`, `LiveElementPrinter` with its `Column` state machine, and `SourcePrinter` with source caches and symbolizer handle.
- Dependencies: DWARF context/types, symbolizer, MC register/subtarget info, formatted streams, and STL/LLVM containers (`DenseMap`, `MapVector`, `StringSet`, `IndexedMap` included though not visibly used here).
- Integration role: provides the API consumed by target-specific pretty-printers in `llvm-objdump.cpp`.
- Risks: ownership/lifetime assumptions are important: `LiveElement` stores raw `const char *` names and `DWARFUnit *`; correctness depends on DWARF context outliving the printer.
- Study notes: `LiveElementsByAddress` and `LiveElementsByEndAddress` are the key indexes; everything else exists to turn those ranges into deterministic output columns.

## `sources/llvm-project/llvm/tools/llvm-objdump/WasmDump.cpp`
- Purpose: WebAssembly-specific dumper implementation for private headers and relocation value formatting.
- Important symbols: `WasmDumper` subclass overriding `printPrivateHeaders`, `createWasmDumper`, and `getWasmRelocationValueString`.
- Dependencies: `llvm/Object/Wasm.h`, shared `objdump::Dumper` base from `llvm-objdump.h`, and wasm relocation/symbol APIs.
- Integration role: `createDumper` in `llvm-objdump.cpp` selects this dumper for `WasmObjectFile`; relocation printing funnels through `getRelocationValueString` to `getWasmRelocationValueString`.
- Risks: relocation formatting appends symbol/index plus addend into caller-provided storage; behavior for no-symbol relocations is special-cased only for the numeric index. Header output is intentionally minimal: only “Program Header” and version.
- Study notes: wasm support here is thin compared with ELF/XCOFF; the main interesting part is how relocations can legitimately lack symbols.

## `sources/llvm-project/llvm/tools/llvm-objdump/WasmDump.h`
- Purpose: wasm-specific declarations exported to the main driver.
- Important symbols: `getWasmRelocationValueString` and `printWasmFileHeader`.
- Dependencies: `SmallVector`, forward declarations for wasm object types and `Error`.
- Integration role: only `getWasmRelocationValueString` is visibly used in the provided code; `printWasmFileHeader` is declared here but not implemented in the visible subset.
- Risks: header/API drift is possible because one declared function is not present in the shown implementation.
- Study notes: keep this paired with `WasmDump.cpp`; it is a minimal shim rather than a full subsystem surface.

## `sources/llvm-project/llvm/tools/llvm-objdump/XCOFFDump.cpp`
- Purpose: XCOFF-specific dumping: file/private headers, auxiliary headers, loader section headers, relocation symbol rendering, symbol metadata helpers, and traceback-table decoding.
- Important symbols: `XCOFFDumper`, `createXCOFFDumper`, `getXCOFFRelocationValueString`, symbol helpers (`getXCOFFSymbolCsectSMC`, `getXCOFFSymbolContainingSymbolRef`, `isLabel`, `getXCOFFSymbolDescription`), and `dumpTracebackTable`.
- Dependencies: XCOFF object/layout types, demangling, MC/disassembly formatting helpers, endian reads, and generic objdump error reporting.
- Integration role: selected by `createDumper` in `llvm-objdump.cpp`; relocation printing and XCOFF symbol-table/disassembly annotations call into these helpers; traceback dumping is invoked mid-disassembly when `TracebackTable` is enabled and a function’s text reaches a traceback table marker.
- Risks: header parsing uses `reinterpret_cast` and optional-size logic, so malformed objects rely on careful offset checks. `dumpTracebackTable` is large and stateful; it mixes decoding, rendering, warning generation, and zero-run compression, which raises maintenance risk.
- Study notes: this file is the richest format-specific implementation in the subset. The auxiliary-header printers are template-assisted to gracefully handle truncated optional headers.

## `sources/llvm-project/llvm/tools/llvm-objdump/XCOFFDump.h`
- Purpose: XCOFF-specific declarations shared with the main driver.
- Important symbols: symbol classification helpers, `getXCOFFRelocationValueString`, and `dumpTracebackTable`.
- Dependencies: full `XCOFFObjectFile` include, plus forward declarations for stream/subtarget/symbol-info types.
- Integration role: consumed heavily by `llvm-objdump.cpp` for disassembly annotations, symbol printing, and relocation formatting.
- Risks: API surface reflects several low-level concepts (`StorageMappingClass`, containing csect symbols, traceback byte dumps); callers need XCOFF-specific knowledge to use it correctly.
- Study notes: good orientation file for which XCOFF behaviors are custom rather than generic.

## `sources/llvm-project/llvm/tools/llvm-objdump/llvm-objdump.cpp`
- Purpose: main driver and most of the generic implementation for CLI parsing, object/archive dispatch, dumper creation, section/symbol/relocation printing, disassembly orchestration, source interleaving, target setup, Build ID fetching, and frontend compatibility for both `llvm-objdump` and `llvm-otool`.
- Important symbols/configuration:
  - Option plumbing: `CommonOptTable`, `ObjdumpOptTable`, `OtoolOptTable`, `parseObjdumpOptions`, `parseOtoolOptions`, `llvm_objdump_main`.
  - Global runtime state: many file-scope/static or `objdump::` globals (`Disassemble`, `PrintSource`, `Prefix`, `DbgVariables`, `MCPU`, `MAttrs`, Mach-O toggles, etc.).
  - Format dispatch: `createDumper`, `dumpInput`, `dumpObject`, `dumpArchive`.
  - Disassembly core: `DisassemblerTarget`, `PrettyPrinter` hierarchy, `disassembleObject(...)`, relocation helpers, mapping-symbol logic, local-label/BBAddrMap/BTF support.
- Dependencies: nearly every LLVM subsystem relevant to binary inspection: object file readers for multiple formats, MC disassembly/printing, DWARF/BTF/symbolization, debuginfod/build-id fetching, option parsing, target registry, and target-specific parsers like AVR/RISCV.
- Integration role: this is the hub. All other files in the subset either provide generated option metadata or format-/feature-specific helpers that this file calls.
- Risks:
  - Extensive global mutable state means behavior depends on parse order and tool mode.
  - Disassembly path is complex and cross-cuts many features: mapping symbols, mixed ISA mode switching, inline relocations, source rendering, target-local label synthesis, and format-specific exceptions.
  - Some logic is subtle enough to warrant scrutiny, such as RISC-V ISA mapping-symbol target caching, CHPE ARM64EC dual-target switching, and Build ID substitution of a “better” binary than the original input.
- Study notes:
  - Read top-down in layers: CLI parsing, dump dispatch, target setup, then the big `disassembleObject`.
  - The pretty-printer subclasses are where target-specific textual layout lives; `DisassemblerTarget` owns MC components, while `SourcePrinter`/`LiveElementPrinter` add debug overlays.
  - The driver deliberately unifies `objdump` and `otool` into one binary by choosing the option table from `argv[0]` stem.
