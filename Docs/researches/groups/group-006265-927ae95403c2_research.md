## `sources/llvm-project/llvm/lib/Bitcode/Reader/CMakeLists.txt`
- Builds the `LLVMBitReader` component library from `BitcodeAnalyzer.cpp`, `BitReader.cpp`, `BitcodeReader.cpp`, `MetadataLoader.cpp`, and `ValueList.cpp`.
- Exposes headers from `${LLVM_MAIN_INCLUDE_DIR}/llvm/Bitcode`, so this target is the reader-side implementation backing public bitcode reader APIs.
- Declares a generated-source dependency on `intrinsics_gen`, which implies reader code consumes generated intrinsic metadata/tables at build time.
- Links against `BitstreamReader`, `Core`, `Support`, and `TargetParser`; this shows the reader depends on LLVM IR/core types, low-level bitstream decoding, utility support, and some target parsing support.
- Integration role: this is the build root that binds metadata/value decoding code into the LLVM bitcode reader subsystem.
- Study note: this file is useful for quickly identifying the implementation surface of the reader library and its minimal LLVM component dependencies.

## `sources/llvm-project/llvm/lib/Bitcode/Reader/MetadataLoader.cpp`
- Purpose: implements metadata decoding for LLVM bitcode, including eager parsing, ThinLTO import-time lazy loading, forward-reference handling, metadata attachment parsing, and multiple generations of debug-info upgrade logic.
- Core internal structures are `BitcodeReaderMetadataList`, `PlaceholderQueue`, and `MetadataLoader::MetadataLoaderImpl`.
  `BitcodeReaderMetadataList` stores metadata entries, tracks unresolved forward refs/cycles, and upgrades legacy type references.
  `PlaceholderQueue` defers operands for distinct nodes until referenced metadata is fully loaded and resolved.
  `MetadataLoaderImpl` owns parsing state: `BitstreamCursor`s, metadata indices, `MDKindMap`, upgrade flags, and callbacks into type/value resolution.
- Important configuration knobs are the hidden command-line flags `import-full-type-definitions` and `disable-ondemand-mds-loading`.
  These directly affect ThinLTO import behavior by choosing between eager full-type materialization and on-demand metadata loading.
- Lazy-loading path:
  `lazyLoadModuleMetadataBlock()` scans the metadata block, indexes `METADATA_STRINGS` and metadata record bit positions, eagerly materializes named metadata, and defers unsupported layouts by returning `false`.
  `lazyLoadOneMDString()` and `lazyLoadOneMetadata()` then materialize records on demand.
  `resolveForwardRefsAndPlaceholders()` iteratively loads unresolved temporaries/forward refs, resolves cycles, and flushes placeholders.
- Parsing surface:
  `parseMetadata()` handles whole module/function metadata blocks.
  `parseOneMetadata()` is the large record decoder for nearly all metadata record kinds, including legacy forms such as `METADATA_OLD_FN_NODE`, `METADATA_OLD_NODE`, and old debug encodings.
  `parseMetadataKinds()` and `parseMetadataAttachment()` decode metadata kind tables and instruction/global attachments.
- Important integration points:
  uses `BitcodeReaderValueList` to resolve value references from metadata;
  uses callback bundle `MetadataLoaderCallbacks` to resolve type IDs and optionally rewrite type-bearing metadata;
  mutates `Module`, `Function`, `Instruction`, and `GlobalObject` by attaching parsed metadata directly.
- Debug-info upgrade logic is a major responsibility.
  Visible upgrade paths include old CU-to-subprogram links, conversion of bare `DIGlobalVariable` to `DIGlobalVariableExpression`, relocation of local CU imports/enums into subprogram `retainedNodes`, legacy `dbg.declare` expression cleanup, and `DIExpression` opcode/version normalization.
- Notable correctness machinery:
  `RefsUpperBound` guards invalid forward refs;
  `TrackingMDRef` avoids expensive/correctness-sensitive copies;
  unresolved `MDNode`s are resolved via `resolveCycles()`;
  old type references are temporarily represented with `MDString`/temporary tuples and later RAUW’d.
- Risks:
  very high format complexity and many version-dependent record layouts make off-by-one field bugs likely;
  several lazy-load failures call `report_fatal_error`, so malformed indexed metadata can hard-fail instead of returning recoverable `Error`;
  some comments explicitly note dropped errors or compatibility hacks;
  upgrade behavior mutates IR/debug metadata and is easy to regress across old bitcode formats.
- Study notes:
  start with `parseMetadata()`, then `lazyLoadModuleMetadataBlock()`, `parseOneMetadata()`, and `resolveForwardRefsAndPlaceholders()`;
  track how `NextMetadataNo` and `MDStringRef.size() + GlobalMetadataBitPosIndex.size()` define the ID space;
  pay special attention to `METADATA_COMPOSITE_TYPE`, `METADATA_SUBPROGRAM`, and attachment parsing because they combine lazy loading, upgrades, and cross-object integration.

## `sources/llvm-project/llvm/lib/Bitcode/Reader/MetadataLoader.h`
- Declares `MetadataLoader`, the public reader-side helper that parses module/function metadata blocks, metadata attachments, and metadata kind tables.
- Uses PIMPL via `std::unique_ptr<MetadataLoaderImpl>`, keeping the large parsing implementation private to the `.cpp`.
- `MetadataLoaderCallbacks` is the key integration contract.
  `GetTypeByID` resolves serialized type IDs.
  `GetContainedTypeID` supports type-contained lookup for callback consumers.
  Optional `MDType` allows caller-provided rewriting/inspection of decoded metadata with type context.
- Exposed operations:
  `parseModuleMetadata()`, `parseFunctionMetadata()`, `parseMetadataAttachment()`, `parseMetadataKinds()`, `getMetadataFwdRefOrLoad()`, `lookupSubprogramForFunction()`, `upgradeDebugIntrinsics()`, and TBAA stripping controls.
- Dependencies are intentionally minimal at the header level: forward declarations for IR/bitstream classes and `llvm/Support/Error.h`.
- Integration role: this is the interface consumed by the rest of the bitcode reader to materialize metadata without exposing the internal lazy-load/upgrade machinery.
- Risk/study note: the API surface looks small, but behavior depends heavily on callbacks and on whether parsing is module-level versus function-level; understanding caller obligations around type/value resolution is important.

## `sources/llvm-project/llvm/lib/Bitcode/Reader/ValueList.cpp`
- Purpose: implements forward-reference management for serialized LLVM `Value`s during bitcode reading.
- `assignValue()` either appends a new value, fills a previously empty slot, or resolves a forward declaration by RAUW’ing uses of the placeholder and deleting it.
- `getValueFwdRef()` is the main lookup path.
  It bounds-checks against `RefsUpperBound`, resizes the table on demand, validates type consistency, asks `MaterializeValueFn` to realize already-known lazy values, and creates `Argument` placeholders for unresolved forward refs.
- Type safety is enforced when a slot is already populated: mismatched requested type returns `nullptr`, and assigning a real value to a placeholder with a different type returns an `illegal_byte_sequence` error.
- Dependencies are LLVM IR value classes plus `Expected`/`Error`; no metadata logic lives here beyond being used by metadata/value readers elsewhere.
- Integration role: this is the value-side analogue to metadata forward-ref tracking, and `MetadataLoader.cpp` calls into it whenever metadata records embed SSA values/constants.
- Risks:
  placeholder values are raw `Argument` objects, so correctness depends on later RAUW/delete sequencing;
  materialization errors from `MaterializeValueFn` are consumed and collapsed to `nullptr`, which hides specific failure causes at this layer.
- Study note: read this together with `ValueList.h` and the metadata reader’s `getValueFwdRef()` wrapper to see how unsupported old constant expressions are converted to poison metadata.

## `sources/llvm-project/llvm/lib/Bitcode/Reader/ValueList.h`
- Declares `BitcodeReaderValueList`, a compact table mapping serialized value IDs to `(WeakTrackingVH, TypeID)` pairs.
- Important state:
  `ValuePtrs` stores entries while allowing referenced values to be deleted safely via `WeakTrackingVH`;
  `RefsUpperBound` caps legal forward references;
  `MaterializeValueFn` is a caller-supplied callback for on-demand value materialization.
- Public API is intentionally vector-like for reader convenience: `size`, `resize`, `push_back`, `clear`, `back`, `pop_back`, `empty`, `shrinkTo`, `operator[]`, and `getTypeID`.
- Reader-specific mutators are `replaceValueWithoutRAUW()`, `getValueFwdRef()`, and `assignValue()`.
  `replaceValueWithoutRAUW()` is notable because it bypasses use-rewriting and should only be safe when callers understand existing references.
- Integration role: central ID-to-value store shared by bitcode reader code that resolves forward refs before full IR materialization.
- Risk/study note: because the API mixes vector semantics with ownership-sensitive IR placeholder handling, callers must preserve the intended lifecycle; `shrinkTo()` and replacement helpers assume no unresolved structural invariants remain.

## `sources/llvm-project/llvm/lib/Bitcode/Writer/BitWriter.cpp`
- Purpose: C API bridge for writing LLVM bitcode from `LLVMModuleRef` to files, file descriptors, or an in-memory buffer.
- Exposed functions are `LLVMWriteBitcodeToFile`, `LLVMWriteBitcodeToFD`, `LLVMWriteBitcodeToFileHandle`, and `LLVMWriteBitcodeToMemoryBuffer`.
- All functions delegate actual serialization to `WriteBitcodeToFile(*unwrap(M), OS)` from the C++ bitcode writer API; this file is a thin wrapper layer rather than a serializer implementation.
- Important behavior:
  `LLVMWriteBitcodeToFile` returns `-1` on `raw_fd_ostream` creation failure and `0` on success.
  FD-based variants always return `0` once the stream is constructed.
  Memory-buffer writing serializes into `std::string` via `raw_string_ostream`, then copies into an owned `MemoryBuffer`.
- Dependencies are the C API header `llvm-c/BitWriter.h`, C++ writer API, `Module`, filesystem support, memory buffers, and LLVM raw streams.
- Integration role: provides ABI-stable entry points for external C consumers while reusing the C++ writer implementation.
- Risks:
  error reporting is coarse, especially for FD and memory-buffer paths;
  memory-buffer path makes a full string copy, which is simple but adds allocation/copy overhead.
- Study note: this file is useful for understanding LLVM’s C ABI wrapping pattern: `unwrap`, stream construction, delegate to C++ API, and `wrap` returned ownership back into C handles.
