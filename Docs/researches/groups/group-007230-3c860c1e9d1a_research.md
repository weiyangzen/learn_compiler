## `sources/llvm-project/llvm/unittests/Analysis/ValueTrackingTest.cpp`
- Purpose: broad regression suite for `llvm/Analysis/ValueTracking.h`, using parsed IR snippets to validate value reasoning, poison/undef propagation, known bits/ranges/alignment, FP class inference, select-pattern recognition, and pointer/allocation discovery.
- Important symbols: `ValueTrackingTest` parses a module and caches `%A`, `%A2..%A7`, `%CxtI..%CxtI3`; specialized fixtures `MatchSelectPatternTest`, `ComputeKnownBitsTest`, and `ComputeKnownFPClassTest` wrap common assertions. Helpers `findInstructionByName{OrNull}` are central to locating named IR values.
- Dependencies: `ValueTracking`, `AssumptionCache`, `FloatingPointPredicateUtils`, `ConstantRange`, `DominatorTree`, `KnownBits`, `KnownFPClass`, `AsmParser`, and `Transforms/Utils/Local`; almost every test is assembly-string driven and depends on `DataLayout`, `AssumptionCache`, and sometimes dominance context.
- Integration role: this file is effectively the semantic contract for many optimizer-facing queries such as `matchSelectPattern`, `computeKnownBits`, `ComputeNumSignBits`, `impliesPoison`, `propagatesPoison`, `canCreatePoison`, `getKnownAlignment`, `computeConstantRange`, `isBytewiseValue`, and `findAllocaForValue`.
- Risks/limits visible in tests: several cases document intentional conservatism (`SPF_UNKNOWN`, recursion-depth cutoffs, shuffle/undef bailouts, non-canonical IR giving only minimal facts). Many assertions depend on exact poison/NaN/zero-sign semantics, so IR or FMF rule changes will break large portions of the suite.
- Study notes: the file is organized by query family, not by IR feature. The most important clusters are select/min-max matching, poison reasoning, `KnownBits` over arithmetic/range metadata/GEPs/absolute symbols, and `KnownFPClass` over attributes, intrinsics, and PHIs.

## `sources/llvm-project/llvm/unittests/Analysis/VectorUtilsTest.cpp`
- Purpose: verifies vector-analysis helpers from `VectorUtils.h`, especially splat detection, shuffle-mask transforms, demanded-elements analysis, and vector-function-shape (`VFShape`) metadata rules.
- Important symbols: `VectorUtilsTest` parses IR and binds `%A`; `BasicTest` builds IR programmatically with `IRBuilder<NoFolder>`. Core APIs under test are `isSplatValue`, `narrowShuffleMaskElts`, `widenShuffleMaskElts`, `getShuffleMaskWithWidestElts`, `getShuffleDemandedElts`, `getHorizDemandedEltsForFirstOperand`, `getSplatIndex`, `getSplatValue`, `VFShape::get`, `updateParam`, and `hasValidParameterList`.
- Dependencies: `VectorUtils`, `ValueTracking`, `AsmParser`, `IRBuilder`, `NoFolder`, `inst_iterator`, and GTest.
- Integration role: protects vector combine/legalization logic that depends on recognizing splats and legal shuffle regroupings, and protects vector-function ABI shape construction used by vectorization infrastructure.
- Risks/limits visible in tests: `FIXME`/`TODO` markers show known gaps around constant-mask splats with `undef` and `getSplatValue` for nonzero inserted lanes. `VFShape` validation encodes strict invariants for OpenMP linear parameters and global predicate uniqueness.
- Study notes: the file splits cleanly into two themes: shuffle/splat reasoning first, then `VFShape` API validation. The latter is useful if studying LLVM’s vector function ABI modeling rather than IR transforms themselves.

## `sources/llvm-project/llvm/unittests/AsmParser/AsmParserTest.cpp`
- Purpose: exercises public assembly-parser entrypoints beyond full-module parsing: constant/type parsing, slot mapping, parser context/source locations, DI expression body parsing, and invalid data layout recovery hooks.
- Important symbols: `parseAssemblyString`, `parseAssembly`, `parseConstantValue`, `parseType`, `parseTypeAtBeginning`, `parseDIExpressionBodyAtBeginning`, `SlotMapping`, and `AsmParserContext`. `ASSERT_EQ_LOC` compares `FileLocRange` values structurally.
- Dependencies: `AsmParserContext`, `Parser`, `SlotMapping`, IR constants/types/modules, `DebugInfoMetadata`, `DataLayout`, and `SourceMgr`.
- Integration role: validates the parser as both a full IR loader and a reusable library for tooling that parses standalone constants/types or needs source-to-IR location mapping.
- Risks/limits visible in tests: many cases assert exact diagnostic text, so wording changes are ABI-like for tests. Non-null-terminated input is a debug/death-test-only contract. Slot mapping is required for anonymous/named type resolution in standalone parse helpers.
- Study notes: the last test (`ParserObjectLocations`) is the main location-tracking contract: functions, blocks, instructions, arguments, and referenced values are all mapped back to source coordinates.

## `sources/llvm-project/llvm/unittests/AsmParser/CMakeLists.txt`
- Purpose: declares the `AsmParserTests` unit-test target.
- Important configuration: `LLVM_LINK_COMPONENTS` is limited to `AsmParser`, `Core`, and `Support`; the target currently builds only `AsmParserTest.cpp`.
- Integration role: keeps this test binary narrowly linked to parser/core support code, which is useful for isolating parser regressions.
- Risks/study notes: if future parser tests start using APIs from other LLVM components, this file must be updated or link failures will surface immediately.

## `sources/llvm-project/llvm/unittests/BinaryFormat/CMakeLists.txt`
- Purpose: declares the `BinaryFormatTests` unit-test target for binary-format support code.
- Important configuration: links only `BinaryFormat` and `TargetParser`; visible sources include `DwarfTest.cpp`, `ELFTest.cpp`, `MachOTest.cpp`, and `MsgPackDocumentTest.cpp`, plus additional tests not shown here.
- Integration role: groups low-level format/encoding tests into one binary rather than per-format executables.
- Risks/study notes: because multiple format families share one target, changes to link requirements or common helpers can affect unrelated test files.

## `sources/llvm-project/llvm/unittests/BinaryFormat/DwarfTest.cpp`
- Purpose: regression coverage for DWARF enum/string conversion helpers, form sizing, formatting, language-name mappings, and human-readable language descriptions.
- Important symbols: `TagString`/`getTag`, `getOperationEncoding`, `LanguageString`/`getLanguage`, `AttributeEncodingString`/`getAttributeEncoding`, `VirtualityString`/`getVirtuality`, `getFixedFormByteSize`, `toDW_LNAME`, `toDW_LANG`, `getSourceLanguageName`, `SourceLanguageNameString`, and `LanguageDescription`.
- Dependencies: `llvm/BinaryFormat/Dwarf.h`, `FormatVariadic`, and macro tables from `Dwarf.def`.
- Integration role: stabilizes the symbolic interfaces used by diagnostics, debug-info tooling, YAML/text parsers, and any code translating between DWARF numeric encodings and readable names.
- Risks/limits visible in tests: behavior is intentionally strict for range markers like `*_lo_user`/`*_hi_user`; many tests are stringly typed and encode precise version cutoffs for language descriptions, so spec updates must be reflected carefully.
- Study notes: the parameterized `LanguageDescription` matrix is the densest part of the file; it doubles as a compact spec for DWARF language-version naming policy.

## `sources/llvm-project/llvm/unittests/BinaryFormat/ELFTest.cpp`
- Purpose: tiny regression test for ELF OSABI name/enum conversion helpers.
- Important symbols: `convertNameToOSABI` and `convertOSABIToName`.
- Dependencies: `llvm/BinaryFormat/ELF.h`.
- Integration role: protects string parsing/rendering used by frontends or object-file utilities that accept textual OSABI names.
- Risks/study notes: unknown names and unknown numeric values normalize to `"none"` / `ELFOSABI_NONE`, so callers should not expect round-tripping of unrecognized values.

## `sources/llvm-project/llvm/unittests/BinaryFormat/MachOTest.cpp`
- Purpose: validates Mach-O header/load-command parsing assumptions and target-triple to CPU type/subtype encoding, including pointer-auth ABI packing for `arm64e`.
- Important symbols: `MAYBE_UnalignedLC`, `MachO::getCPUType`, `MachO::getCPUSubType`, `swapStruct`, and the `CPU_TYPE_*` / `CPU_SUBTYPE_*` constants.
- Dependencies: `llvm/BinaryFormat/MachO.h`, `llvm/TargetParser/Triple.h`, and host endianness utilities.
- Integration role: protects object-generation and object-inspection code that derives Mach-O architecture fields from `Triple`, and ensures encoded ptrauth subtype bits match policy.
- Risks/limits visible in tests: `UnalignedLC` is disabled on big-endian hosts due to UB/strict-alignment concerns; many assertions depend on exact error strings and exact numeric subtype encodings.
- Study notes: the subtype tests cover a broad ARM/Thumb family map, so this file is a practical reference for LLVM’s Mach-O architecture normalization rules.

## `sources/llvm-project/llvm/unittests/BinaryFormat/MsgPackDocumentTest.cpp`
- Purpose: exercises `MsgPackDocument` as both a tree model and a serializer/parser for MessagePack and YAML.
- Important symbols: `Document`, `DocNode`, node factories (`getNode`, `getArrayNode`, `getMapNode`, `getEmptyNode`), `copyNode`, `readFromBlob`, `writeToBlob`, `fromYAML`, `toYAML`, and merge callbacks passed to `readFromBlob`.
- Dependencies: `llvm/BinaryFormat/MsgPackDocument.h` and GTest.
- Integration role: validates core document semantics needed by tools that store structured data in MessagePack while also exposing YAML for inspection/editing.
- Risks/limits visible in tests: equality/order is defined across documents for scalars and recursively for arrays/maps; merge behavior is callback-driven and can mutate destination nodes in place; a `FIXME` notes imperfect YAML boolean handling for quoted `"true"`/`"false"`.
- Study notes: the file has three main layers: value semantics (`==`, `<`, copy independence), binary MessagePack I/O, and YAML bridging. The map YAML output also implies deterministic key ordering in serialization.
