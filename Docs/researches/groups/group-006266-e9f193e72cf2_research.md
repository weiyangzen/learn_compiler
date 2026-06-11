## `sources/llvm-project/llvm/lib/Bitcode/Writer/BitcodeWriter.cpp`

Purpose: this is the main LLVM IR-to-bitcode serializer. It writes full module bitcode, ThinLTO per-module summaries, combined summary indexes, string/symbol tables, Darwin wrapper headers, and embedded bitcode/cmdline globals.

Important symbols/configuration:
- `cl::opt` flags control writer behavior: `IndexThreshold` (metadata lazy-load index cutoff), `FlushThreshold` (stream flushing), `CombinedIndexMemProfContext` (emit memprof context in combined index, debug-build biased), and `PreserveBitcodeUseListOrder`.
- Core writer classes split responsibilities:
  - `BitcodeWriterBase` for shared stream/version support.
  - `ModuleBitcodeWriterBase` for `Module`, `ValueEnumerator`, summary-index/value-id mapping.
  - `ModuleBitcodeWriter` for full module serialization.
  - `IndexBitcodeWriter` for combined ThinLTO index serialization.
  - `ThinLinkBitcodeWriter` for reduced per-module thin-link bitcode.
  - Public façade `BitcodeWriter`.
- Large helper surface manually encodes IR enums/flags into bitcode records: linkage, visibility, DLL storage, TLS mode, comdat kind, atomics, fast-math/overflow flags, attributes, constant ranges, memprof/callsite data.
- `writeBlockInfo()` defines the abbrev layout; the file-local enum values depend on this exact emission order.
- `writeModuleInfo()`, `writeConstants()`, `writeFunction()`, `writeModuleMetadata()`, `writePerModuleGlobalValueSummary()`, and `writeCombinedGlobalValueSummary()` are the main structural emission stages.

Dependencies:
- Heavy dependence on LLVM IR classes, `ValueEnumerator`, `BitstreamWriter`, `StringTableBuilder`, bitcode constants in `LLVMBitCodes.h`, summary/index types, memprof/radix-tree utilities, `irsymtab`, `TargetRegistry`, `Triple`, and `SHA1`.
- Reader compatibility is implicit: many record layouts are hand-packed to match `BitcodeReader` expectations, even when comments say writer-local constants need only be internally consistent.

Integration role:
- This file is the implementation behind public APIs such as `WriteBitcodeToFile`, `writeIndexToFile`, `writeThinLinkBitcodeToFile`, and `embedBitcodeInModule`.
- It sits on the boundary between in-memory IR/summary structures and all persisted LLVM bitcode artifacts, including special cases for Mach-O wrapping and embedded `.llvmbc`/`.llvmcmd` sections.

Risks:
- Very schema-sensitive: record field order, abbrev numbering, backpatched offsets, and relative value-id encoding must stay aligned with readers.
- Summary emission is strict about invariants; anonymous functions in summary paths trigger `report_fatal_error`.
- Symtab generation failures are intentionally swallowed, so malformed IR can still serialize but with degraded auxiliary data.
- Memprof/context handling differs by build mode and flags, which can create format/behavior divergence across builds.
- Several target/object-format paths end in `llvm_unreachable`, so unsupported formats fail hard rather than degrade.

Study notes:
- Read `ModuleBitcodeWriter::write()` first to understand emission order.
- Treat `ValueEnumerator` as the central state machine: type IDs, value IDs, metadata IDs, comdat IDs, and use-list preservation all flow through it.
- Separate “full module bitcode” from “summary/index bitcode”: they share helpers but write different block sets and payload density.
- The string table is accumulated during writing and emitted later; many records store string offsets/sizes rather than inline text.

## `sources/llvm-project/llvm/lib/Bitcode/Writer/BitcodeWriterPass.cpp`

Purpose: this file exposes the bitcode writer as both a new-pass-manager pass and a legacy `ModulePass`.

Important symbols/configuration:
- `BitcodeWriterPass::run` is the NPM entry point. It optionally requests `ModuleSummaryIndexAnalysis` when `EmitSummaryIndex` is enabled, then calls `WriteBitcodeToFile`.
- `WriteBitcodePass` is the legacy pass wrapper. It stores `raw_ostream &OS` and `ShouldPreserveUseListOrder`, writes plain bitcode in `runOnModule`, and declares `setPreservesAll()`.
- `INITIALIZE_PASS_*` macros register the legacy pass under `"write-bitcode"`.
- `createBitcodeWriterPass` and `isBitcodeWriterPass` are the legacy API hooks.

Dependencies:
- Depends on pass infrastructure, `ModuleSummaryAnalysis`, and the public writer API in `BitcodeWriter.h`.

Integration role:
- This is the pipeline-facing adapter layer. It does not serialize directly; it bridges pass managers to the implementation in `BitcodeWriter.cpp`.
- The NPM path can emit summary indexes and module hashes; the legacy path shown here always writes without summary/hash emission.

Risks:
- There is a feature gap between pass-manager variants: legacy `WriteBitcodePass` ignores summary index and module-hash emission entirely.
- The default legacy constructor writes to `dbgs()`, which is easy to misuse if instantiated implicitly.
- The pass reports all analyses preserved because it is output-only; that is correct only as long as writing never mutates the module.

Study notes:
- If behavior differs between `opt`/new PM and older pass pipelines, check this file first.
- The real serialization logic is elsewhere; this file is mainly about pass registration and option plumbing.

## `sources/llvm-project/llvm/lib/Bitcode/Writer/CMakeLists.txt`

Purpose: build definition for the `LLVMBitWriter` component library.

Important symbols/configuration:
- Builds `LLVMBitWriter` from `BitWriter.cpp`, `BitcodeWriter.cpp`, `BitcodeWriterPass.cpp`, and `ValueEnumerator.cpp`.
- Declares `intrinsics_gen` as a build dependency.
- Links against `Analysis`, `Core`, `MC`, `Object`, `ProfileData`, `Support`, and `TargetParser`.

Dependencies:
- The link list matches what the implementation uses: IR/core support, object/symbol handling, MC/target lookup, and profile/memprof infrastructure.

Integration role:
- This is the packaging point that turns the writer sources into a reusable LLVM component consumed by other tools/libraries.

Risks:
- Link/component drift is the main maintenance risk: adding new runtime dependencies in source without updating this file will fail builds or create missing-symbol issues.
- `intrinsics_gen` is an ordering dependency; if generated headers/definitions move, this build rule must track it.

Study notes:
- This file quickly defines the writer subsystem boundary for this directory: serialization core, pass wrapper, and value enumeration live together in one component.
