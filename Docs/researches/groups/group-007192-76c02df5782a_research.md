## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/verdef-section.yaml`
Purpose: regression test for `obj2yaml` dumping of ELF `SHT_GNU_verdef`. It checks default-field elision (`Info` omitted when equal to definition count; entry fields like `Version=1`, zeroed `Flags/Hash`, explicit `VDAux`) and validates failure paths for unsupported `vd_version != 1` and out-of-bounds `vd_aux`. Dependencies/integration: `yaml2obj`, `obj2yaml`, `FileCheck`, ELF `.dynstr` emission via `DynamicSymbols: []`. Risk/study note: this file documents current tool limitations, so behavior here is intentionally asymmetric between round-trip success and parse rejection.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/verneed-section.yaml`
Purpose: verifies `obj2yaml` can serialize `SHT_GNU_verneed` into YAML and omit `Info` when it matches dependency count. Important structure: `Dependencies` list with per-DSO `File`, version, and per-entry `Name/Hash/Flags/Other`; `DynamicSymbols` forces related string/symbol tables. Integration role: round-trip coverage for GNU version requirement sections. Risk/study note: the test is mostly about formatting/default suppression, not deep semantic validation of versioning rules.

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/versym-section.yaml`
Purpose: checks YAML dumping of ELF `SHT_GNU_versym`. Important fields: section links to `.dynsym`, fixed `EntSize: 0x2`, and `Entries: [0, 3, 4]` version indices paired with two global dynamic symbols. Integration role: ensures `obj2yaml` emits compact scalar-array form for version symbol tables. Risk/study note: this covers only happy-path serialization, not malformed entry counts or link mismatches.

## `sources/llvm-project/llvm/test/tools/obj2yaml/MachO/debug-aranges.yaml`
Purpose: Mach-O `obj2yaml` test for recognized DWARF section decoding of `__debug_aranges`. It asserts structured emission under `DWARF.debug_aranges` when parsing succeeds, raw `content` fallback when the internal DWARF length is corrupt, and support for non-`__DWARF` segment names. Dependencies: `yaml2obj`, `obj2yaml`, Mach-O segment/section metadata, DWARF parser. Risk/study note: fallback-to-raw is a key contract here; parser failure must not lose bytes.

## `sources/llvm-project/llvm/test/tools/obj2yaml/MachO/raw-linkedit.yaml`
Purpose: round-trip test for Mach-O binaries with raw `__LINKEDIT` bytes preserved. Important pieces: explicit `LC_DYLD_CHAINED_FIXUPS`, exports trie, symbol/string tables, and a top-level `__LINKEDIT` hex blob checked with `--raw-segment=linkedit`. Integration role: protects raw-segment dumping, especially when structured decoding is incomplete or intentionally bypassed. Risk/study note: this is ABI-sensitive; offsets and command sizes must stay internally consistent.

## `sources/llvm-project/llvm/test/tools/obj2yaml/MachO/simple-exporttrie.yaml`
Purpose: validates round-trip of a simple Mach-O export trie and cross-checks with `llvm-nm --dyldinfo-only`. Important symbols/config: `LinkEditData.ExportTrie` root node plus one child `_foo` at `0x3FB0`, matching `LC_DYLD_INFO_ONLY` export range and symbol/string tables. Integration role: tests structured `LinkEditData` emission rather than opaque `__LINKEDIT` bytes. Risk/study note: even simple tries depend on correct node offsets and terminal sizes, so off-by-one encoding bugs would surface here.

## `sources/llvm-project/llvm/test/tools/obj2yaml/MachO/unrecognized-debug-section.yaml`
Purpose: ensures unrecognized Mach-O debug sections like `__debug_foo` are dumped as raw section `content`, not misparsed as DWARF. Important config: standard `LC_SEGMENT_64` + `__DWARF` segment metadata with 5-byte payload. Integration role: negative coverage for DWARF section-name dispatch. Risk/study note: protects against over-eager parser expansion when new `__debug_*` names appear.

## `sources/llvm-project/llvm/test/tools/obj2yaml/Minidump/basic.yaml`
Purpose: broad round-trip test for minidump YAML/object conversion and `-o` output parity. Important structures: `SystemInfo`, Linux-specific streams (`LinuxAuxv`, `LinuxMaps`), `ModuleList`, `ThreadList`, `Exception`, `MemoryList`, `Memory64List`, and `MemoryInfoList`; checks normalization of numbers and some quoting differences on re-dump. Integration role: end-to-end schema coverage for many stream types in one fixture. Risk/study note: because the check file tolerates output normalization, it is better for serializer stability than byte-exact formatting.

## `sources/llvm-project/llvm/test/tools/obj2yaml/XCOFF/aix.yaml`
Purpose: baseline XCOFF parse/dump test for both 32-bit and 64-bit magic numbers. Important symbols/config: two sections with relocations, two symbols with `AUX_CSECT`, and architecture-specific file offsets plus 32/64-bit auxiliary layout differences (`SectionOrLength` vs `SectionOrLengthLo/Hi`). Integration role: verifies `obj2yaml`’s XCOFF structural decoding across widths. Risk/study note: offset expectations are format-width-sensitive, so this is a good reference for header-size effects.

## `sources/llvm-project/llvm/test/tools/obj2yaml/XCOFF/aux-symbols.yaml`
Purpose: detailed XCOFF auxiliary symbol parsing coverage for 32-bit and 64-bit objects, plus error reporting on bad aux counts/types. Important symbols: `AUX_FILE`, `AUX_CSECT`, `AUX_FCN`, `AUX_EXCEPT`, `AUX_SECT`, `AUX_STAT`, `AUX_SYM`; encoding uses packed `SymbolAlignmentAndType` that round-trips into decoded fields. Integration role: exercises storage-class-specific aux interpretation in `obj2yaml`. Risk/study note: the negative cases are as important as the positive ones because XCOFF aux records are context-sensitive.

## `sources/llvm-project/llvm/test/tools/obj2yaml/XCOFF/invalid-section.yaml`
Purpose: negative XCOFF test for malformed section payload/relocation extents. Important checks: section data past EOF and relocation table past EOF, both producing precise “unexpectedly encountered” diagnostics. Integration role: guards low-level bounds checking in XCOFF readers. Risk/study note: failures happen before semantic decoding; this is mostly about safe file slicing.

## `sources/llvm-project/llvm/test/tools/obj2yaml/XCOFF/invalid-symbol.yaml`
Purpose: negative XCOFF symbol tests. Important failure modes: invalid `SectionIndex` when resolving symbol section names, and invalid string-table offset when resolving symbol names. Integration role: covers two common symbol-layer corruption paths after basic header parsing succeeds. Risk/study note: the string-table test explicitly overrides `Length: 0`, so it documents how YAML can force malformed binary state.

## `sources/llvm-project/llvm/test/tools/obj2yaml/XCOFF/truncated-file-header.yaml`
Purpose: single-purpose regression that `obj2yaml` rejects a truncated XCOFF file header. Dependency: external binary fixture `Inputs/aix_xcoff_truncated_file_header.o`. Integration role: smoke test for top-level file-size validation. Study note: minimal test, but it anchors an important first-read failure message.

## `sources/llvm-project/llvm/test/tools/obj2yaml/output-file.yaml`
Purpose: tests `obj2yaml -o` behavior for explicit output files, stdin input, and error-path non-creation. Important checks: output file is created for normal runs, suppressed on parse failure, and bad destination paths surface `ENOENT`. Integration role: CLI behavior coverage rather than object-format semantics. Risk/study note: useful when changing command-line plumbing because it verifies side effects, not just stdout.

## `sources/llvm-project/llvm/test/tools/opt-viewer/Inputs/basic/or.c`
Purpose: source input for opt-viewer HTML generation. Important symbols: declaration-only `bar`, trivial wrapper `foo`, and `Test` containing a vectorizable loop, a fully unrollable loop, and three inlining sites. Dependencies: includes `or.h`; pragmas and call structure are chosen to provoke optimization remarks. Study note: `c` and `n` are unused on purpose; the file is a remark generator, not a correctness program.

## `sources/llvm-project/llvm/test/tools/opt-viewer/Inputs/basic/or.h`
Purpose: header-based duplicate of the `Test` pattern, producing remarks tied to an included file rather than the `.c` translation unit. Important symbols: `TestH`, same loop/call structure as `Test`. Integration role: exercises opt-viewer’s ability to attribute remarks to headers and generate separate HTML pages. Risk/study note: it relies on `foo`/`bar` declarations coming from surrounding compilation context.

## `sources/llvm-project/llvm/test/tools/opt-viewer/Inputs/basic/or.yaml`
Purpose: synthetic optimization-remark dataset consumed by opt-viewer. Important records: `Missed`, `Analysis`, and `Passed` for `inline`, `loop-unroll`, `loop-vectorize`, plus one multiline remark; debug locations span both `or.c` and `or.h`. Integration role: canonical input that drives all “basic” HTML golden outputs. Risk/study note: line/column coordinates are the binding contract; changing source files requires coordinated updates here and in HTML goldens.

## `sources/llvm-project/llvm/test/tools/opt-viewer/Inputs/suppress/s.opt.yaml`
Purpose: remark dataset for suppression/filtering behavior in Swift-mode opt-viewer output. Important content: many `sil-generic-specializer` and `sil-inliner` remarks, but the generated golden keeps only the unsuppressed `main` inlining entry. Integration role: tests pass-name/function filtering rather than general rendering. Risk/study note: quotes and Swift mangled-like names are part of the display contract.

## `sources/llvm-project/llvm/test/tools/opt-viewer/Inputs/suppress/s.swift`
Purpose: Swift source paired with suppression remarks. Important symbols: global array `s`, loop in `f()`, and top-level call `f()`. Integration role: supplies source lines for rendered HTML anchors and remark placement. Study note: source is intentionally simple because the test focus is suppression, not optimization complexity.

## `sources/llvm-project/llvm/test/tools/opt-viewer/Inputs/unicode-function-name/s.opt.yaml`
Purpose: verifies remark parsing/rendering when callee names contain Unicode (`•`). Important record: one `sil-inliner` `Passed` remark at `s.swift:12:16`. Integration role: regression for Unicode-safe parsing, HTML generation, and hyperlink text. Risk/study note: even a single record is enough because the failure mode is usually encoding/escaping.

## `sources/llvm-project/llvm/test/tools/opt-viewer/Inputs/unicode-function-name/s.swift`
Purpose: Swift source with a Unicode infix operator function. Important symbols: `infix operator •`, operator implementation, `@inline(never)` wrapper `g`, and expression `1 • 2` inside `g` call. Integration role: anchors Unicode remark locations for opt-viewer HTML. Risk/study note: mixing Unicode identifiers with HTML output is the core concern.

## `sources/llvm-project/llvm/test/tools/opt-viewer/Outputs/basic/basic_or.c.html`
Purpose: golden HTML for `or.c` remarks. Important implementation details: inline JS `toggleExpandedMessage`, table layout with line/hotness/pass/source/context columns, color-coded classes, anchor targets like `#L10`, and multiline remark expansion markup. Integration role: output oracle for opt-viewer’s rendered per-source page. Risk/study note: this file encodes both semantic placement and exact HTML structure, so even harmless template changes will churn it.

## `sources/llvm-project/llvm/test/tools/opt-viewer/Outputs/basic/basic_or.h.html`
Purpose: golden HTML page for header-based remarks from `or.h`. Important details: same rendering machinery as `basic_or.c.html`, but with header-specific line numbers and remark rows. Integration role: verifies separate source-page generation for included files. Study note: compare against `basic_or.c.html` to see which rendering behavior is shared versus source-location-specific.

## `sources/llvm-project/llvm/test/tools/opt-viewer/Outputs/basic/index.html`
Purpose: golden summary index for the basic opt-viewer dataset. Important content: per-remark rows linking into `basic_or.c.html`/`basic_or.h.html`, alternating row classes, and pass-color classes in the final column. Integration role: checks global aggregation/sorting of remarks across multiple files. Risk/study note: ordering is part of the contract; changes in remark sort keys will break this file first.

## `sources/llvm-project/llvm/test/tools/opt-viewer/Outputs/basic/style.css`
Purpose: golden stylesheet shared by generated opt-viewer HTML outputs. Important symbols: table layout classes, pass-state colors (`column-entry-red/green/white/yellow`), tooltip styling, and appended Pygments token classes. Integration role: rendering baseline for all HTML goldens. Risk/study note: includes generated syntax-highlighting CSS, so edits should preserve compatibility with Pygments class names emitted by the renderer.

## `sources/llvm-project/llvm/test/tools/opt-viewer/Outputs/filter/basic_or.c.html`
Purpose: filtered golden HTML for `or.c`, where non-inline remarks are removed. Important difference from basic output: vectorize/unroll/multiline rows are absent while inline rows remain intact. Integration role: verifies remark-pass filtering at per-file page level. Study note: useful diff target against the unfiltered page to understand filter semantics.

## `sources/llvm-project/llvm/test/tools/opt-viewer/Outputs/filter/basic_or.h.html`
Purpose: filtered golden HTML for `or.h`. Important content: only inline remarks remain; loop-related rows are removed. Integration role: same filter coverage as above, but for header-attributed remarks. Study note: confirms filtering is content-based, not filename-based.

## `sources/llvm-project/llvm/test/tools/opt-viewer/Outputs/filter/index.html`
Purpose: filtered summary index containing only inline-pass rows. Important behavior: links and row striping remain, but vectorize/unroll/multiline entries are omitted. Integration role: verifies top-level aggregation respects suppression/filter criteria. Risk/study note: if filtering is implemented late in the pipeline, this file catches leaks better than per-source pages.

## `sources/llvm-project/llvm/test/tools/opt-viewer/Outputs/suppress/index.html`
Purpose: suppressed-output golden index for Swift remarks. Important content: only one `sil-inliner` row for `main` survives. Integration role: confirms suppression rules collapse a richer remark set to a minimal visible subset. Study note: good signal for default ignore lists or pass-based suppression logic.

## `sources/llvm-project/llvm/test/tools/opt-viewer/Outputs/suppress/s.swift.html`
Purpose: suppressed golden HTML page for `s.swift`. Important detail: the sole rendered remark links back to `#L6` inside the same file and appears at line 12 context. Integration role: proves source-page generation still works after suppression reduces the remark set. Risk/study note: intra-page hyperlink correctness matters here because caller/callee locations are both Swift.

## `sources/llvm-project/llvm/test/tools/opt-viewer/Outputs/unicode-function-name/index.html`
Purpose: golden index for Unicode-function-name test. Important content: single row pointing to `s.swift:12:16` with pass `sil-inliner`. Integration role: confirms Unicode does not break summary-page generation. Study note: small but encoding-sensitive.

## `sources/llvm-project/llvm/test/tools/opt-viewer/Outputs/unicode-function-name/s.swift.html`
Purpose: per-source golden HTML for Unicode Swift operator remarks. Important detail: rendered inline remark text preserves `s.• infix(_:_)` and links to source line 3. Integration role: regression for UTF-8 handling in HTML bodies and anchors. Risk/study note: escaping must preserve both Unicode glyphs and embedded quotes.

## `sources/llvm-project/llvm/test/tools/opt-viewer/lit.local.cfg`
Purpose: lit gating for opt-viewer tests. Important configuration: requires `have_opt_viewer_modules` feature and unconditionally disables on Windows due to multiprocessing differences. Integration role: prevents known-environment failures from polluting test results. Study note: if Windows support changes, this is the first place to revisit.

## `sources/llvm-project/llvm/test/tools/sancov/AArch64/lit.local.cfg`
Purpose: target gating for sancov AArch64 tests. Important config: marks directory unsupported unless `AArch64` backend is registered in `config.root.targets`. Integration role: keeps coverage-tool tests architecture-aware. Study note: purely harness configuration, no runtime logic.

## `sources/llvm-project/llvm/test/tools/sancov/X86/Inputs/foo.cpp`
Purpose: auxiliary source used by sancov X86 tests. Important symbol: `__attribute__((noinline)) void foo()` printing `"foo\n"`, ensuring a distinct call target/basic block for coverage. Dependencies: `<stdio.h>`, `<string>` though only `printf` is used. Study note: the `noinline` attribute is essential for stable coverage site separation.

## `sources/llvm-project/llvm/test/tools/sancov/X86/Inputs/test.cpp`
Purpose: main sancov X86 input used to generate `.sancov` coverage artifacts. Important symbols: external `foo`, non-inlined `bar(std::string)`, and `main` with argc-controlled branch to `foo`, unconditional `bar("str")`, and `printf("main\n")`. Integration role: creates predictable differential coverage sets between two executions. Risk/study note: comments document the exact build/run recipe, which is part of the test provenance.

## `sources/llvm-project/llvm/test/tools/sancov/X86/lit.local.cfg`
Purpose: lit gating for x86 sancov tests. Important config: unsupported unless `X86` target exists. Integration role: avoids backend-dependent failures. Study note: style differs slightly from AArch64 file but behavior is equivalent.

## `sources/llvm-project/llvm/test/tools/sancov/XCOFF/lit.local.cfg`
Purpose: target gating for XCOFF-related sancov tests. Important config: requires `PowerPC` backend. Integration role: matches XCOFF’s platform/backend assumptions. Study note: this is infrastructure-only, but necessary for stable cross-target test runs.

## `sources/llvm-project/llvm/test/tools/yaml2obj/Archives/regular.yaml`
Purpose: comprehensive `yaml2obj` archive writer test. Important coverage: empty archives via default magic, mutual exclusion of `Content` and `Members`, arbitrary magic sizes, multi-member archive headers with field padding, per-field length validation, and all-default member records. Integration role: documents and tests the YAML archive schema at the CLI level. Risk/study note: field widths are strict archive ABI constraints; this file is the primary reference for them.

## `sources/llvm-project/llvm/test/tools/yaml2obj/COFF/basic-arm64.yaml`
Purpose: basic PE/COFF ARM64 executable generation and round-trip. Important config: populated optional header with ARM64 image base, three sections including `.pdata`, and `ExceptionTable` directory pointing at `.pdata`. Integration role: sanity coverage for ARM64-specific COFF emission and `obj2yaml` re-dump of virtual addresses. Study note: minimal code bytes, but enough to validate header sizing and directory layout.

## `sources/llvm-project/llvm/test/tools/yaml2obj/COFF/basic-mips.yaml`
Purpose: basic COFF MIPS object generation with relocation round-trip. Important symbols/config: `.text` with `IMAGE_REL_MIPS_JMPADDR` relocation against external symbol `main`; header machine `IMAGE_FILE_MACHINE_R4000`. Integration role: architecture-specific relocation encoding coverage. Risk/study note: test is small but format-specific; relocation type names are the core contract.

## `sources/llvm-project/llvm/test/tools/yaml2obj/COFF/invalid-alignment.yaml`
Purpose: negative COFF writer test for section alignment overflow. Important field: `Alignment: 16384` on `.text` triggers `section alignment is too large`. Integration role: enforces writer-side validation of encoded alignment bits. Study note: this is about YAML-to-binary validation, not parser behavior.

## `sources/llvm-project/llvm/test/tools/yaml2obj/COFF/invalid-raw-data.yaml`
Purpose: negative COFF test for incompatible section content specifications. Important rule: `StructuredData` and `SizeOfRawData` cannot coexist. Integration role: protects ambiguous raw-layout semantics in section emission. Study note: error location is YAML-source-specific, so parser diagnostics matter here.

## `sources/llvm-project/llvm/test/tools/yaml2obj/COFF/load-config.yaml`
Purpose: exhaustive COFF `LoadConfig` structured-data coverage across 64-bit, 32-bit, defaulted, oversized, undersized, and invalid-size cases. Important symbols/config: `OptionalHeader.LoadConfigTable`, `.rdata` `StructuredData: - LoadConfig: ...`, many Guard/CF/XFG fields, and targeted negative checks (`unknown key`, `Size must be at least 4`). Integration role: primary schema test for structured PE load-config serialization. Risk/study note: size-dependent field availability is the main subtlety; later fields are only legal when `Size` reaches them.

## `sources/llvm-project/llvm/test/tools/yaml2obj/COFF/mixed-data.yaml`
Purpose: negative COFF writer test forbidding simultaneous `StructuredData` and `SectionData`. Integration role: validates that binary content sources are mutually exclusive. Study note: pairs with `invalid-raw-data.yaml`; together they define the section-content API boundaries.

## `sources/llvm-project/llvm/test/tools/yaml2obj/COFF/structured-data.yaml`
Purpose: positive COFF test for generic `StructuredData` emission into raw section bytes. Important payload kinds: `UInt32` and raw `Binary`, verified through `.rdata` hex dump. Integration role: base coverage for higher-level structured section emitters like `LoadConfig`. Study note: useful as the simplest reference for endianness/layout of structured-data primitives.

## `sources/llvm-project/llvm/test/tools/yaml2obj/COFF/symbol-index.yaml`
Purpose: tests relocation symbol reference selection in `obj2yaml` round-trips. Important behavior: relocations against duplicate symbol names use `SymbolTableIndex`, while unique names use `SymbolName`; source YAML deliberately contains two `.rdata` symbols plus external `foo`. Integration role: preserves unambiguous serialization of relocations when names collide. Risk/study note: this is a format usability test as much as a correctness test.

## `sources/llvm-project/llvm/test/tools/yaml2obj/COFF/variable-number-rva.yaml`
Purpose: tests `NumberOfRvaAndSize` defaults and non-default values in PE optional headers. Important coverage: omitted/default `16`, zero directories, truncated `6`, and extended `18` with extra `UnknownRVA/UnknownSize` slots; round-trip expectations adjust accordingly. Integration role: guards optional-header directory table sizing logic. Risk/study note: serializer behavior intentionally changes output verbosity when the count differs from 16.

## `sources/llvm-project/llvm/test/tools/yaml2obj/COFF/xrelocs.yaml`
Purpose: verifies COFF extended relocation-table handling with `IMAGE_SCN_LNK_NRELOC_OVFL`. Important config: section has two actual relocations but encoded relocation count `65535`, requiring overflow semantics; alignment `16` is also checked. Integration role: ABI-sensitive coverage for large-relocation-count section headers. Study note: the test keeps the relocation list tiny while forcing the overflow flag, which isolates header logic from scale.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/DWARF/debug-abbrev.yaml`
Purpose: broad DWARF `.debug_abbrev` writer test. Important coverage: structured generation from `DWARF.debug_abbrev`, raw-content and zero-filled-size alternatives, conflict errors with section `Content/Size`, section-header override behavior, automatic abbreviation code assignment, reserved/raw numeric tags/forms, and duplicate table-ID rejection when used by `debug_info`. Integration role: defines the YAML schema for abbreviation tables and override precedence. Risk/study note: abbreviation code generation/reset across tables is a subtle contract captured here.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/DWARF/debug-addr.yaml`
Purpose: exhaustive `.debug_addr` emission test across DWARF32/64, little/big endian, varied `AddressSize`/`SegmentSelectorSize` combinations, raw-content/size modes, override semantics, empty-table handling, and invalid-size diagnostics. Important fields: per-table `Version`, optional `Format`, `Entries` with `Address` and/or `Segment`, and explicit `Length`. Integration role: canonical test for one of the more size-sensitive DWARF sections. Risk/study note: empty-entry cases intentionally allow otherwise invalid sizes, so validation depends on whether actual integers must be written.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/DWARF/debug-aranges.yaml`
Purpose: comprehensive `.debug_aranges` writer test covering DWARF32/64, both endiannesses, raw-content and zero-filled section alternatives, override behavior, invalid address-size handling, default address-size derivation from ELF class, auto-length computation, and empty-section emission. Important symbols/config: `Descriptors` list of `Address/Length`, per-table `CuOffset`, `Version`, and `SegmentSelectorSize`. Integration role: reference for alignment/padding rules in address-range tables. Risk/study note: padding and terminator entry sizes vary with address size/format, which is where regressions usually happen.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/DWARF/debug-gnu-pubnames.yaml`
Purpose: tests `.debug_gnu_pubnames` structured emission and error handling. Important fields: `Length`, `Version`, `UnitOffset`, `UnitSize`, and `Entries` with required `DieOffset`, `Descriptor`, and `Name`; also raw-content, size-only, and header-override modes. Integration role: defines YAML schema for GNU public names tables. Risk/study note: required-key diagnostics are explicitly checked, so schema validation quality matters here.

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/DWARF/debug-gnu-pubtypes.yaml`
Purpose: parallel to `debug-gnu-pubnames.yaml`, but for `.debug_gnu_pubtypes`. Important symbols/config: same header fields, entries with required `Descriptor`, and the same conflict/override/error matrix. Integration role: keeps pubtypes schema behavior aligned with pubnames while using distinct section naming. Study note: this is effectively a sister test; differences are mostly payload bytes and section name.
