## `sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/expected-origin.html`
Golden HTML fixture for `llvm-original-di-preservation` with origin tracking enabled. It exercises three report areas: location bugs, SP bugs, and variable location bugs; the distinguishing symbol is the extra `Origin` column containing `<details><pre>` stack traces for `DbgLocOrigin`/`InstCombine` call chains. It depends on stable table captions, column order, pass names, and raw stack-trace text, so it is brittle to formatting churn, address changes, or path changes in debug builds. Study note: this is the rendered counterpart of `origin.json`, and the summary table must aggregate the two visible `LoopVectorizePass` entries.

## `sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/expected-sample.html`
Expected HTML report for a simpler sampled debugify input without origin stacks. Important fields are the location-bug table rows for `extractvalue`/`insertvalue`, the absence of `Origin`, and the summary count `8` for pass `no-name`. Integration role is a golden file for HTML emission and summary generation; risk is that visible rows and summary counts are intentionally not the same here, so tests likely cover sampling/report truncation behavior as emitted, not a one-row-per-bug invariant.

## `sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/expected-skipped.html`
Golden HTML for a mixed case with one location bug and multiple variable-location bugs across several source files and passes. Key configuration points are pass labels like `Simplify the CFG` and `Combine redundant instructions`, explicit `drop` actions, and “No bugs found” placeholders for SP bugs. It integrates as a regression fixture for skipped/filtered debug-location preservation reporting; risk is high brittleness around table structure and exact textual pass names.

## `sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/origin.json`
Line-delimited JSON input describing two bug records with `origin` stack traces. Important keys are `file`, `pass`, and nested `bugs` arrays holding `action`, `bb-name`, `fn-name`, `instr`, `metadata`, and multiline `origin`; the format is NDJSON, not a single JSON array. It feeds the HTML report above, and the main risk is parser code assuming one JSON document or normalized whitespace in stack traces.

## `sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/sample.json`
Single JSON bug payload for the non-origin reporting path. The important symbols are repeated `DILocation` bug entries for functions `fn`/`fn1` under pass `no-name`; it drives report generation and summary counting. Risk is mainly around duplicate bug handling and preserving row order/counts when converting to HTML.

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/ClassLayoutTest.cpp`
Synthetic C++ source used to generate a PDB for class-layout inspection in `llvm-pdbutil`. It deliberately covers nested typedefs/enums, member functions, globals, virtual inheritance, UDT kind differences (`struct`/`class`/`union`), and bitfields. Dependencies are MSVC `cl`/`link` with `/Zi` and `/GR-`; integration role is to seed rich type records for layout dumping. Risk: layout is ABI- and compiler-specific, so this source is tightly coupled to MSVC CodeView/PDB behavior.

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/ComplexPaddingTest.cpp`
PDB input source focused on complicated class padding and inheritance cases. Key symbols are `TestVB`, `TestNVB`, `TestVBLayout`, `TestIVBBase`, `TestIVBDerived`, and `TestIVBMergedDerived`, which combine virtual bases, non-virtual bases, destructors, and data members to force nontrivial layouts. It integrates into padding/layout tests; main risk is sensitivity to ABI layout rules and required declarations such as custom `operator delete` and virtual functions to force vftables/vbptr-like metadata.

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/FilterTest.cpp`
PDB generation source for symbol filtering/dumping features. It mixes nested types in `FilterTestClass`, globals of different sizes, an enum variable, and functions `AFunc`/`BFunc`/`CFunc` to provide sortable/filterable symbols. Integration is likely around `llvm-pdbutil` name/type/function filters; risk is test brittleness if compiler reorders emitted symbols or optimizes away unused entities.

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/LoadAddressTest.cpp`
Minimal PDB input with only `main`. Purpose is likely to exercise load-address logic without unrelated symbols. It has almost no dependencies beyond the documented compile/link flags; study note: its value is in being intentionally sparse.

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/PrettyFuncDumperTest.cpp`
PDB input for pretty-printing function signatures. It covers free functions, array parameters, function-pointer typedefs, variadic functions, templates, anonymous-namespace overloads, namespace-scoped variadics, and member functions with/without varargs. Integration is direct: feed `llvm-pdbutil` dumper code with signature edge cases; risk lies in name mangling and signature rendering being MSVC/CodeView-specific.

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/SimplePaddingTest.cpp`
Large synthetic layout corpus for padding analysis. Important symbols are many structs whose comments document intended padding scenarios: unions, aligned structs, inheritance gaps, empty bases, vftables, multiple inheritance, nested padding, aggregates, and multi-vtable inheritance. It is a comprehensive ABI fixture for `llvm-pdbutil` padding reporting; risk is high coupling to Windows/MSVC layout rules and to comments staying synchronized with emitted debug info.

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/TypeQualifiersTest.cpp`
PDB input for type qualifier rendering. It stresses `const`, `volatile`, `__restrict`, member pointers, restricted member functions, typedefs of qualified pointer/array types, and namespace-scoped data. Integration role is validating CodeView-to-text formatting of qualifiers; risk is that `__restrict` and member-function qualifiers are compiler-extension-heavy and may change emission details.

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/TypeServerTest.cpp`
Minimal source compiled with `/FdTypeServerTest.pdb` to exercise type-server PDB behavior. The only code symbol is `main`; the interesting configuration is the compile flag, not the body. Study note: this file exists to generate external type-server metadata rather than rich program structure.

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/UsingNamespaceTest.cpp`
Small PDB input for `using namespace` handling. Important symbols are namespace `NS`, `foo`, and unqualified call from `main`, which lets tests check how imported namespace names are reflected or resolved. Risk is minimal; the test is intentionally narrow.

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/forward-refs1.yaml`
YAML CodeView TPI stream fixture describing a forward-reference struct `Foo` and its later full definition. Key records are `LF_STRUCTURE` with `ForwardReference`, `LF_POINTER`, `LF_MFUNCTION`, `LF_FIELDLIST`, and the final non-forward `LF_STRUCTURE` sharing the same unique name `.?AUFoo@@`. It integrates with `yaml2obj`/PDB tooling tests for forward-ref resolution; risk is manual type-index consistency (`4096+`) across records.

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/forward-refs2.yaml`
Same pattern as `forward-refs1.yaml`, but for `Bar` with field `b`. Its purpose is to provide a second forward-ref case so tests can compare/merge independent UDT definitions. Main risk is again the hand-maintained type-index graph and strict unique-name matching.

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/local-regrel-indir.yaml`
DBI stream fixture containing `S_LOCAL` followed by `S_DEFRANGE_REGISTER_REL_INDIR`. Important fields are register `335`, `BasePointerOffset: 48`, `OffsetInUdt: 0`, and the live range tuple. It targets symbol-dumping support for indirect register-relative locals; risk is that numeric register encoding must match the consumer’s architecture table.

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/register-records.yaml`
Compact DBI fixture for `S_REGREL32` and `S_REGREL32_INDIR`. It exercises printing of ordinary and indirect register-relative symbols with `RSP`, offsets `56` and `64`, and an `OffsetInUdt` for member access. Integration role is narrow but ABI-relevant because these are low-level CodeView symbol record forms.

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/symbol-offset.yaml`
Large DBI symbol-stream fixture for procedure/local symbol offset handling, especially nested `S_INLINESITE` scopes. Key records are `S_GPROC32`, `S_FRAMEPROC`, multiple `S_LOCAL`/`S_DEFRANGE_FRAMEPOINTER_REL` pairs, nested inline sites, and `PtrParent`/`PtrEnd` offsets tying scope structure together. It supports tests that reconstruct symbol ranges and nesting; the main risk is fragility from manually maintained byte offsets and inline-scope boundaries.

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/lit.local.cfg`
Local lit config enabling a `diasdk` feature when `config.have_dia_sdk` is true. It integrates DIA-dependent `llvm-pdbutil` tests without globally requiring the SDK. Risk is low; the only study point is feature gating.

## `sources/llvm-project/llvm/test/tools/llvm-profdata/Inputs/update_memprof_inputs.sh`
Helper script that regenerates memprof raw-input fixtures by compiling embedded C/C++ snippets with a caller-supplied `clang`. Important configuration is `DEFAULT_MEMPROF_FLAGS`, `DEFAULT_HIST_FLAGS`, two associative arrays mapping test names to source snippets/extra flags, and `MEMPROF_OPTIONS=log_path=stdout` to capture `.memprofraw`. It integrates test fixture maintenance for `llvm-profdata`; risks include shell portability (`bash`, `realpath`, arrays), dependence on sanitizer/memprof-capable clang/lld, and silent fixture drift if compiler output changes.

## `sources/llvm-project/llvm/test/tools/llvm-profdata/lit.local.cfg`
Extends lit suffix handling to include `.proftext`. Integration is straightforward: it lets local `llvm-profdata` tests treat textual profile fixtures as test files. Risk is negligible.

## `sources/llvm-project/llvm/test/tools/llvm-profgen/Inputs/etm-opencsd.yaml`
ELF YAML fixture carrying two executable sections and large raw instruction byte streams extracted from OpenCSD sample traces. Important symbols are ARM `foo` and `bar`, section addresses, and `.ARM.attributes`; the comments explicitly tie it to ETM trace decoding verification. It integrates with `llvm-profgen` ETM decoding tests; risk is that the binary blobs are opaque and must stay aligned with whatever trace expectations the tests assert.

## `sources/llvm-project/llvm/test/tools/llvm-profgen/Inputs/split-dwarf-single.o.yaml`
ELF relocatable object fixture for split DWARF “single” mode. Key pieces are paired `.debug_*` and `.debug_* .dwo` sections, `SHF_EXCLUDE` flags, a small `debug_addr` table, and the embedded build instructions documenting how the object was produced. Integration role is validating `llvm-profgen` handling of profiling-oriented split DWARF metadata from a single object; risk is that raw hex-encoded DWARF is hard to maintain manually.

## `sources/llvm-project/llvm/test/tools/llvm-profgen/Inputs/split-dwarf-split.dwo.yaml`
Companion DWO-only ELF fixture for true split DWARF mode. It contains only `.dwo` string, abbrev, info, and string-offset sections plus the original build recipe in comments. Study note: paired with the previous file, it isolates consumer behavior when debug info lives entirely in the `.dwo`.

## `sources/llvm-project/llvm/test/tools/llvm-profgen/lit.local.cfg`
Local lit config for `llvm-profgen`. It restricts suffixes to `.test`, `.ll`, `.s`, `.yaml` and marks the suite unsupported unless `"X86"` is present in `config.root.targets`. Integration is architecture gating for tests that assume x86 support.

## `sources/llvm-project/llvm/test/tools/llvm-rc/Inputs/webpage1.html`
Tiny HTML input containing only text content. It likely serves as a baseline resource input for `llvm-rc` HTML/resource embedding tests. Risk is low; the file’s value is its minimality.

## `sources/llvm-project/llvm/test/tools/llvm-rc/Inputs/webpage2.html`
Minimal HTML containing an `<img src="kittens.bmp">` and a comment stating it should not embed the image. Purpose is to test that `llvm-rc` does not recursively embed external assets referenced by HTML. Study note: the comment is effectively part of the test specification.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/Inputs/cxx-cli-aux.cpp`
One-line C++/CLI auxiliary source compiled with `-clr`. Important symbol is `__declspec(appdomain) int PerAppDomain`, which should produce managed/CLI-specific metadata in the COFF object. Integration role is as an input object for `llvm-readobj` CLI/COFF inspection tests.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/Inputs/has-exdllcharacteristics.yaml`
COFF YAML image with a populated debug directory and normal `DLLCharacteristics`. Purpose is to test reporting of extended DLL/debug characteristics from a realistic PE optional header plus `.rdata` debug payload. Key fields are `Machine: AMD64`, `IMAGE_FILE_DLL`, the debug RVA/size, and the RSDS-style blob in section data; risk is that most payload bytes are opaque but structurally important.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/Inputs/pseudoreloc.i386.yaml`
Hand-authored 32-bit PE fixture for pseudo-relocation parsing. Important symbols are `___RUNTIME_PSEUDO_RELOC_LIST__`, `___RUNTIME_PSEUDO_RELOC_LIST_END__`, `__pei386_runtime_relocator`, and import/IAT tables plus relocation-like encoded data in `.rdata`/`.data`. It integrates ABI-level readobj tests for MinGW-style runtime pseudo-relocations; risk is high because section bytes, symbol placeholders, and list bounds must remain consistent.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/Inputs/pseudoreloc.x86_64.yaml`
64-bit counterpart to the previous pseudo-reloc fixture. It keeps the same logical structure but uses AMD64 headers, 64-bit addresses, and symbol names without leading underscores. Study note: together these files validate architecture-specific decoding of the same runtime relocation concept.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm-unwind-opcodes.s`
Thumb/ARM assembly test verifying `llvm-readobj --unwind` decodes verbose `.xdata` bytecode sequences into human-readable prologue/epilogue opcodes. Important symbols are `func0`-`func5`, `.pdata` runtime-function entries, and manually written `.xdata` records matched by extensive `FileCheck` expectations. Integration is direct unwind-opcode coverage; risk is synchronization between actual instruction streams, raw unwind bytes, and checked decoded text.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm-unwind-packed.s`
ARM packed-unwind test using `.pdata` inline packed records instead of separate `.xdata`. It covers many combinations of return types, homed parameters, chaining, fragments, stack adjustments, and register save patterns across `func6`-`func29`. This is a dense ABI decoder corpus; the main risk is semantic drift if packed bitfield decoding changes, since every `.long` constant is hand-derived.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-many-epilogs.s`
Regression test for ARM64 unwind metadata with `EpilogueScopes: 256`. The file intentionally uses truncated `.xdata` so `llvm-readobj` should fail, but only after reporting the large epilogue-scope count. Integration role is guarding against old `uint8_t` truncation bugs; risk is low beyond the crafted malformed input.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-packed-epilog.s`
ARM64 test for packed epilogue data plus an attached exception handler. Key fields are the `.xdata` header bytes, a single `end` opcode in the prologue, and explicit handler routine/parameter words `0x11223344` and `0x55667788`. It exercises `ExceptionData: Yes` decoding in packed form.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-packed-symbol-name.yaml`
YAML fixture checking symbol-name resolution for packed ARM64 unwind info. The important configuration is a `.pdata` section whose record points at a function starting at `.text+0`, and `FileCheck` expects `Function: entry (0x140001000)`. Integration role is name selection rather than unwind semantics.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-packed-unwind-pac.s`
ARM64 packed-unwind test specifically for pointer authentication. The packed `.pdata` word encodes `CR=2`, and the expected decoded prologue includes `pacibsp`, `stp x29, lr`, and `mov x29, sp`. It integrates PAC-aware unwind decoding; risk is that PAC opcodes are architecture-specific and easy to regress in display logic.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-packed-unwind.s`
Broad ARM64 packed-unwind interpretation suite with `func1`-`func18`. Important configuration is the matrix of packed `.pdata` words exercising combinations of floating-point saves, integer saves, homed parameters, chained frame records, large/small frame sizes, and different `CR` modes. It is a high-value decoder conformance file; risk is the density of encoded constants and their tight coupling to exact textual rendering.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-unwind-opcodes.s`
ARM64 non-packed unwind-opcode test with explicit `.xdata` bytes. It validates decoded prologue opcodes `add fp, sp, #16`, `mov fp, sp`, `str d8`, `str x19`, and an epilogue scope reversing them. Integration role is bytecode-level decoder coverage; risk is manual opcode encoding errors.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-unwind-pac.s`
ARM64 explicit `.xdata` PAC test. Expected decoding shows `pacibsp` in the prologue and `autibsp` in the epilogue around stack adjustment and saved registers. It complements the packed PAC test by covering the non-packed opcode path.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-unwind-preferred-symbol.yaml`
COFF YAML checking that unwind display prefers the external function symbol `func` over an internal label target from `.pdata` relocation resolution. Important symbols are `func`, `$LN4`, and the `.pdata` relocation against `$LN4`; integration is symbol-selection logic in readobj output. Risk is low but the test is sensitive to tie-breaking behavior.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-unwind-preferred-symbol2.yaml`
Second preferred-symbol test where `.pdata` relocations point to `.text` plus immediate offsets, and readobj should still print `func1`/`func2`. Important elements are two functions in one `.text`, one shared `.xdata`, and `.pdata` records using section relocations plus offsets. Study note: this distinguishes symbol lookup from raw relocation target naming.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-unwind-reference.yaml`
YAML fixture validating several ways of referencing ARM64 exception records: section base plus offset, direct symbol, and symbol plus offset. Important symbols are `func`, `func2`, `func3`, `func4`, `func3_xdata`, and the four small unwind payloads in `.xdata`. It integrates low-level reference-resolution tests; risk is maintaining relocation math and displayed names/offsets together.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-unwind-save_any_reg.s`
ARM64 opcode-decoder test for “save any reg” forms. `func` exercises chained `save next` opcodes before a wide vector save/restore pattern, while `func2` uses generic `str` forms for `x0`, `d0`, `q0`, and frame records. Integration role is covering rarely used generalized save encodings; risk is that these opcodes are opaque and easy to miscount.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-win-error1.s`
Negative ARM64 unwind test with intentionally bad opcodes `0xef` and `0xff` embedded in `.xdata`. The expected behavior is graceful display of “Bad opcode!” entries rather than a hard failure. It exercises decoder error reporting on malformed-but-readable streams.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-win-error2.s`
Negative test for malformed unwind header sizing. The first `.xdata` word encodes an impossible `CodeWords` requirement relative to actual section size, and `llvm-readobj --unwind` is expected to abort with `LLVM ERROR: Malformed unwind data`. Integration role is boundary validation for unwind-header parsing.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64-win-error3.s`
Negative test for opcode overrun within allocated unwind data. The crafted trailing opcode `0xe0` requires more bytes than remain, and the expected output explicitly reports that the opcode goes past the unwind data. It targets precise bounds-check diagnostics in the decoder.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64ec-chpe.yaml`
Multi-document YAML fixture for CHPE/ARM64EC load-config parsing. Document 1 tests version-1 CHPE metadata with code maps, entry-point ranges, and redirections; document 2 tests version-2 extra fields like `AuxiliaryDelayloadIAT`; document 3 is a truncated-file error case. Integration is `llvm-readobj --coff-load-config`; risk is structural complexity across documents and pointer/RVA consistency.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64ec.yaml`
Minimal COFF header fixture asserting that `IMAGE_FILE_MACHINE_ARM64EC` is recognized and printed as `COFF-ARM64EC`. It contains only an empty `.text` section and a static section symbol. Study note: this is a pure format-identification smoke test.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64x-reloc-invalid.yaml`
Large multi-document negative-test suite for ARM64X dynamic relocation validation. Each document isolates one failure mode: bad RVA lookup, out-of-bounds section index, oversized directory offset, invalid directory size, truncated relocation payloads, bad block sizes/alignment, unexpected terminators, invalid relocation types/value sizes, unaligned RVAs/page RVAs, unsupported table version, and premature EOF. Integration role is defensive parsing coverage for `llvm-readobj` load-config/dynamic-relocation code; risk is chiefly maintenance burden due to many hand-authored malformed binaries.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64x-reloc.yaml`
Positive ARM64X dynamic relocation suite plus hybrid-object hex-dump/export behavior. Document 1 and 2 validate version 1 and version 2 relocation table formats, CHPE metadata printing, decoded `VALUE`/`ZERO`/`DELTA` entries, and ARM64X-to-ARM64EC hybrid hex remapping; document 3 checks export RVA rewriting in the hybrid view. This file is central for ARM64X relocation semantics, and the risk is very high coupling between relocation encodings, transformed hex dumps, and dual-architecture reporting.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/arm64x.yaml`
Minimal format-identification test for `IMAGE_FILE_MACHINE_ARM64X`. Like `arm64ec.yaml`, it only needs an empty `.text` section and section definition symbol to ensure `llvm-readobj` prints `COFF-ARM64X`. Low risk, high clarity.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/call-graph-profile-err.s`
Negative COFF assembly test for `.llvm.call-graph-profile` parsing. It intentionally provides only 9 bytes for a record that should be two 4-byte symbol indexes plus one 8-byte weight, and checks for a stream-short error. Integration role is malformed-section validation for `--cg-profile`.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/call-graph-profile.s`
Positive COFF assembly test for call-graph profile dumping. It defines symbols `a`-`e` and three well-formed profile records in `.llvm.call-graph-profile`, expecting named `From`/`To` edges and weights `32`, `11`, and `20`. Risk is low; the section layout is simple and directly documents the format.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/exports-forwarder.yaml`
COFF YAML DLL fixture for forwarded exports. The export table encodes one export named `LoadLibrary` forwarded to `kernel32.LoadLibrary`, and the comments document the original toolchain recipe used to make the sample. Integration is `llvm-readobj --coff-exports` handling of forwarder RVAs rather than ordinary code RVAs.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/unwind-arm64-image.yaml`
Full ARM64 PE image fixture with `.text`, `.rdata`/`.xdata`, and `.pdata`, used to test image-mode unwind parsing rather than object-mode parsing. Important symbols are `entry`, `_ZN4RAIID2Ev`, `__gxx_personality_seh0`, and the exception handler parameter `0x801FFFF`; the checked output covers function address resolution, epilogue scopes, and attached handler data. Risk is moderate because image RVAs, symbol table entries, and unwind blobs must stay aligned.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/unwind-x86_64-image.yaml`
x86_64 PE image counterpart for unwind parsing. It checks both version-2 and version-1 x64 unwind info, including epilog opcodes, `ALLOC_SMALL`, handler flags, and personality-function resolution. Integration role is image-mode x64 unwind coverage; study note: unlike the ARM64 case, unwind info lives in classic x64 `.xdata` format.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/x86_64-unwind-preferred-symbol-gcc.yaml`
Object-level x86_64 unwind test for GCC-like section-relative `.pdata` relocations. Important symbols are external `func1`/`func2`, section symbol `.text`, and shared `.xdata`; the expected output should prefer function names over section names for start/end addresses. It exercises symbol selection heuristics in the x64 unwind printer.

## `sources/llvm-project/llvm/test/tools/llvm-readobj/COFF/x86_64-unwind-preferred-symbol-msvc.yaml`
MSVC-style preferred-symbol test where `.pdata` relocations point at `$LN4` labels and separate `$unwind$func*` symbols. The key behavior is that readobj should still print `func1`/`func2` for function ranges while using unwind-symbol names for unwind-info addresses. It complements the GCC-flavored case and is sensitive to COFF symbol-table tie-breaking.
