## `sources/llvm-project/llvm/unittests/ProfileData/InstrProfTest.cpp`
- Purpose: exhaustive unit coverage for LLVM instrumentation-profile read/write paths: indexed profile records, sparse vs non-sparse output, weighted counts, summary metadata, value profiling, temporal profiles, MemProf payloads, symbol remapping, and symtab creation.
- Important symbols/config: `InstrProfTest`/`SparseInstrProfTest`/`MaybeSparseInstrProfTest` fixtures, parametrized `InstrProfReaderWriterTest` over sparse flag, profile weight, and `llvm::endianness`; helpers `ErrorEquals`, `getMemProfDataForTest`, `makeFullMIB`/`makePartialMIB`, `makeRecord`, `EqualsRecord`, `getCalleeAddress`, `addValueProfData`. Tests exercise `InstrProfWriter`, `IndexedInstrProfReader`, `ProfileSummary`, `InstrProfSymtab`, value kinds (`IPVK_IndirectCallTarget`, `IPVK_VTableTarget`, `IPVK_MemOPSize`), MemProf versions 3/4, and PGO/IRPGO naming helpers.
- Integration role, risks, study notes: this is effectively the contract suite for serialized instrprof binary semantics, metadata attachment, remapping compatibility, and merge behavior. Risk areas emphasized by tests are counter saturation, site truncation at 255 values, deprecated-name fallback, sparse profile elision of zero-count functions, endian handling, and correct callstack/frame mapping in MemProf. Study this first for expected behavior of `InstrProfWriter`/`Reader`.

## `sources/llvm-project/llvm/unittests/ProfileData/ItaniumManglingCanonicalizerTest.cpp`
- Purpose: validates equivalence-class construction and canonicalization for Itanium manglings, including type/name/encoding fragment remaps, namespace aliasing, substitutions, recursive equivalences, and known unsupported forward-template-reference cases.
- Important symbols/config: local data model `Equivalence`, `EquivalenceClass`, `Testcase`; helpers `getTestcases`, `getForwardTemplateReferenceTestcases`, and templated `testTestcases<CanonicalizeFirst>`. Uses `ItaniumManglingCanonicalizer::addEquivalence`, `canonicalize`, `lookup`, and error enum `EquivalenceError`.
- Integration role, risks, study notes: this defines expected remapping semantics consumed by symbol-remapping/profile compatibility layers. Tests highlight ordering sensitivity (`ManglingAlreadyUsed`), invalid fragment rejection, ctor/dtor non-equivalence, array-bound distinctions, and the deliberate gap around forward template references. Good file to read alongside the remapping reader tests.

## `sources/llvm-project/llvm/unittests/ProfileData/MemProfTest.cpp`
- Purpose: covers MemProf data model behavior beyond instrprof container tests: raw symbolized reader behavior, serialization/deserialization across schema and version variants, callstack mapping, radix-tree encoding, YAML parsing/writing, and allocation hot/cold classification thresholds.
- Important symbols/config: mocked `SymbolizableModule` (`MockSymbolizer`) drives `RawMemProfReader`; helpers `makeInliningInfo`, `makeSegments`, `specifier`, `FrameContains`, `makePartialMIB`. Tests exercise `PortableMemInfoBlock`, `IndexedMemProfRecord`, `IndexedCallstackIdConverter`, `CallStackRadixTreeBuilder`, `YAMLMemProfReader`, YAML serializers, and global threshold options like `MemProfUseHotHints`.
- Integration role, risks, study notes: this is the behavioral spec for converting runtime/raw memprof stacks into indexed/profile records and for schema-sensitive persistence. Risks called out are symbolization filtering of runtime frames, missing callstack/frame IDs, version 2 vs 4 ID linearization differences, packed-struct access concerns, and threshold-based classification depending on command-line option state.

## `sources/llvm-project/llvm/unittests/ProfileData/PGOCtxProfReaderWriterTest.cpp`
- Purpose: round-trip tests for contextual PGO profile bitcode-like serialization and parsing of `ContextNode` trees, including error detection for malformed roots/targets and version mismatches.
- Important symbols/config: fixture `PGOCtxProfRWTest` builds raw `ContextNode` graphs with `createNode`; `checkSame` recursively compares raw nodes against parsed `PGOCtxProfContext`. Uses `PGOCtxProfileWriter`, `PGOCtxProfileReader`, `BitcodeAnalyzer`, `DenseSet`, and writer options like `IncludeEmpty` and version override.
- Integration role, risks, study notes: validates on-disk format shape (`<Metadata BlockID>`, `<Context BlockID>`, `<CalleeIndex>` visible via analyzer) and reader invariants: roots must have valid counters, duplicate roots/duplicate callsite targets are rejected, zero-entry roots are normally dropped unless `IncludeEmpty` is enabled. Useful as the compatibility contract for context-profile tooling.

## `sources/llvm-project/llvm/unittests/ProfileData/SampleProfTest.cpp`
- Purpose: verifies sample-profile writer/reader behavior across text, raw binary, and extbinary formats, with remapping, MD5 naming mode, summary metadata round-trips, overflow saturation, and suffix-elision policy semantics.
- Important symbols/config: fixture `SampleProfTest` owns `SampleProfileWriter`/`Reader`; helpers `createWriter`, `readProfile`, `createRemapFile`, `verifyProfileSummary`, `testRoundTrip`, `setupFcnSamplesForElisionTest`. Core types are `FunctionSamples`, `FunctionId`, `SampleProfileMap`, `ProfileSymbolList`, and formats `SPF_Text`, `SPF_Binary`, `SPF_Ext_Binary`.
- Integration role, risks, study notes: extbinary’s lazy-loading behavior is explicitly tested (`Baz` absent when function not in module), remapping bridges type/name equivalences, and metadata serialization optionally includes partial-profile flags/ratio. Risk points are counter saturation, format-specific symbol handling, and suffix-elision policy drift (`default`, `selected`, `none`) affecting profile lookup keys.

## `sources/llvm-project/llvm/unittests/ProfileData/SymbolRemappingReaderTest.cpp`
- Purpose: focused parser tests for textual symbol remapping files consumed by profile remappers.
- Important symbols/config: fixture `SymbolRemappingReaderTest` wraps `MemoryBuffer` and `SymbolRemappingReader`; tests cover syntax errors, demangling failures per fragment kind, bad mapping order, and successful insertion/lookup equivalence behavior.
- Integration role, risks, study notes: this is the thin front door for remap files used elsewhere in profile tests. Ordering matters because earlier remaps reserve manglings; diagnostics are expected to be file/line specific. Pair with `ItaniumManglingCanonicalizerTest.cpp` to understand semantic vs textual failure modes.

## `sources/llvm-project/llvm/unittests/Remarks/BitstreamRemarksFormatTest.cpp`
- Purpose: freeze-file for ABI/format constants of LLVM bitstream remarks container.
- Important symbols/config: asserts `remarks::ContainerMagic`, `CurrentContainerVersion`, block IDs (`META_BLOCK_ID`, `REMARK_BLOCK_ID`), and record IDs (`RECORD_META_*`, `RECORD_REMARK_*`).
- Integration role, risks, study notes: these tests intentionally fail when wire-format constants change, forcing conscious updates. This is ABI-sensitive coverage; read it before modifying `BitstreamRemarkContainer.h`.

## `sources/llvm-project/llvm/unittests/Remarks/BitstreamRemarksParsingTest.cpp`
- Purpose: validates bitstream remark parsing, mainly via YAML->bitstream->bitstream-parser round-trips plus direct content inspection and C API checks.
- Important symbols/config: helper `parseGood` creates a YAML parser, serializes with `RemarkSerializer`, reparses with bitstream parser, and compares `remarks::Remark`; `parseBad` checks container-level errors. Tests inspect `Remark`, `Argument`, `RemarkLocation`, and the C API (`LLVMRemarkParser*`, `LLVMRemarkEntry*`).
- Integration role, risks, study notes: this file binds YAML and bitstream implementations together, so failures may originate in either side. It documents current supported remark types, mandatory EOF behavior, and top-level container validation (`RMRK` magic). The FIXME block also shows missing malformed-bitstream coverage.

## `sources/llvm-project/llvm/unittests/Remarks/BitstreamRemarksSerializerTest.cpp`
- Purpose: bitstream serializer golden tests using `BitcodeAnalyzer` output as the stable observable format.
- Important symbols/config: helpers `checkAnalyze` and `check`; exercises standalone vs separate-meta modes, prefilled `StringTable`, optional fields (debug loc, hotness, args), and platform-specific external file path macro `EXTERNALFILETESTPATH`.
- Integration role, risks, study notes: strong regression net for exact block/record layout and string-table ordering. Any serializer change that reorders strings, abbreviations, or meta emission will trip these tests, so they are effectively wire-format snapshots.

## `sources/llvm-project/llvm/unittests/Remarks/CMakeLists.txt`
- Purpose: build manifest for `RemarksTests`.
- Important symbols/config: links LLVM components `BitReader`, `Remarks`, `Support`; registers the unit-test sources through `add_llvm_unittest(RemarksTests ...)`.
- Integration role, risks, study notes: this is the only visible build-layer declaration for the remarks test target. Component linkage is minimal and useful when narrowing test dependencies or split-target work.

## `sources/llvm-project/llvm/unittests/Remarks/RemarksAPITest.cpp`
- Purpose: C++ API tests for in-memory `remarks::Remark` behavior.
- Important symbols/config: covers `operator==`, `operator!=`, `clone`, `getArgsAsMsg`, and `remarks::StringTable::internalize`; uses `RemarkLocation` and argument vectors with and without debug locations.
- Integration role, risks, study notes: this is the lightweight semantic contract for value semantics and string interning. Internalization tests are pointer-sensitive, so changes to ownership or string storage strategy will affect it.

## `sources/llvm-project/llvm/unittests/Remarks/RemarksLinkingTest.cpp`
- Purpose: validates `RemarkLinker` behavior for merging remark streams, deduplicating, filtering, auto-detecting external-file references, and serializing combined output to YAML or bitstream.
- Important symbols/config: helpers `serializeAndCheck` and overloaded `check`; uses `RemarkLinker::link`, `setKeepAllRemarks`, `setExternalFilePrependPath`, and bitstream verification through `BitcodeAnalyzer`.
- Integration role, risks, study notes: documents that remarks without debug locations are dropped by default in YAML linking but preserved when configured or when serializing to bitstream in these tests. Also checks propagation of parse/file errors through external metadata indirection.

## `sources/llvm-project/llvm/unittests/Remarks/RemarksStrTabParsingTest.cpp`
- Purpose: unit tests for parsed remark string-table indexing.
- Important symbols/config: uses `remarks::ParsedStringTable` and `Expected<StringRef>` to verify correct splitting on `\0` and out-of-bounds diagnostics.
- Integration role, risks, study notes: small but ABI-relevant because bitstream remark parsing relies on this table. Boundary behavior for empty tables is explicit.

## `sources/llvm-project/llvm/unittests/Remarks/YAMLRemarksParsingTest.cpp`
- Purpose: comprehensive YAML remark parser tests, including normal parsing, metadata-wrapped input, error reporting, C API behavior, and content extraction.
- Important symbols/config: helpers `parseGood`, `parseGoodMeta`, `parseExpectError`, `parseExpectErrorMeta`; exercises `createRemarkParser`, `createRemarkParserFromMeta`, parser EOF semantics, metadata header parsing, and C API types like `LLVMRemarkParserRef`.
- Integration role, risks, study notes: this is the schema contract for YAML remarks and YAML meta headers. It is especially useful for diagnosing user-facing parser errors because expected messages are asserted closely. Meta parsing also covers prepend-path behavior for external-file loading.

## `sources/llvm-project/llvm/unittests/Remarks/YAMLRemarksSerializerTest.cpp`
- Purpose: golden tests for YAML serializer output and YAML metadata sidecar emission.
- Important symbols/config: helpers `check` and `checkStandalone`; exercises serializer with/without prefilled `StringTable`, standalone vs meta modes, and `StringRef` length-safety via truncated views.
- Integration role, risks, study notes: output formatting is intentionally exact, so whitespace/alignment changes are breaking for these tests. The `StringRef` OOB-read test is notable: it verifies serializer honors explicit lengths rather than relying on C-string termination.

## `sources/llvm-project/llvm/unittests/SandboxIR/CMakeLists.txt`
- Purpose: build manifest for `SandboxIRTests`.
- Important symbols/config: links `AsmParser`, `SandboxIR`, `Core`, `Analysis`; registers test sources including `IntrinsicInstTest.cpp`, `PassTest.cpp`, `RegionTest.cpp`, `OperatorTest.cpp`, and others not shown here.
- Integration role, risks, study notes: shows SandboxIR tests depend on both IR parsing and analysis infrastructure. If new SandboxIR APIs need coverage, this is the target to extend.

## `sources/llvm-project/llvm/unittests/SandboxIR/IntrinsicInstTest.cpp`
- Purpose: verifies SandboxIR intrinsic-instruction wrappers mirror underlying LLVM intrinsic instruction behavior.
- Important symbols/config: fixture parses IR with several intrinsics (`llvm.sideeffect`, `llvm.assume`, `llvm.uadd.sat.i8`, `llvm.smax.i8`); test compares `sandboxir::IntrinsicInst` against `llvm::IntrinsicInst` for `classof`, intrinsic ID, associativity/commutativity, assume-like classification, and `mayLowerToFunctionCall`.
- Integration role, risks, study notes: this is an adapter-consistency test for SandboxIR’s wrapped instruction model. Any divergence between SandboxIR forwarding logic and LLVM core APIs should show up here first.

## `sources/llvm-project/llvm/unittests/SandboxIR/OperatorTest.cpp`
- Purpose: checks SandboxIR operator wrapper classes for poison/overflow/FP-math flag queries.
- Important symbols/config: tests `sandboxir::Operator::hasPoisonGeneratingFlags`, `OverflowingBinaryOperator` no-wrap APIs, and `FPMathOperator` fast-math queries plus printed `FastMathFlags` comparison against LLVM IR equivalents.
- Integration role, risks, study notes: this is largely parity testing between SandboxIR and LLVM operator semantics. The stringified fast-math comparison implies no direct `operator==` on flags is used here, so formatting changes in flag printing could indirectly matter.

## `sources/llvm-project/llvm/unittests/SandboxIR/PassTest.cpp`
- Purpose: validates SandboxIR pass abstractions and pass-manager pipeline parsing for function and region passes.
- Important symbols/config: fixture builds parsed modules and `sandboxir::Context`; local test passes derive from `FunctionPass`/`RegionPass`; tests cover `getName`, `runOnFunction`/`runOnRegion`, debug-only printing, `FunctionPassManager`/`RegionPassManager`, and `setPassPipeline` parsing with auxiliary args `(...)` and main args `<...>`.
- Integration role, risks, study notes: this file defines expected pass-manager UX and parser error cases. Debug-only `EXPECT_DEATH` checks show naming and pipeline syntax are assertion-enforced, so malformed pipelines are treated as programmer errors rather than recoverable runtime failures.
