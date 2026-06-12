# Research: sources/cmake/Utilities/cmzstd/lib/decompress/zstd_ddict.c

## Purpose

This file implements the internal logic for `ZSTD_DDict`, the pre-digested dictionary object used during decompression. It owns dictionary storage policy, entropy-table loading, dictionary-ID extraction, static and dynamic allocation paths, and copying dictionary-derived parameters into a live `ZSTD_DCtx`.

## Important APIs/Data Structures

- `struct ZSTD_DDict_s` is defined here. It contains `dictBuffer`, `dictContent`, `dictSize`, `entropy` (`ZSTD_entropyDTables_t`), `dictID`, `entropyPresent`, and `ZSTD_customMem cMem`.
- Accessor helpers `ZSTD_DDict_dictContent()` and `ZSTD_DDict_dictSize()` expose the retained dictionary bytes.
- `ZSTD_copyDDictParameters(ZSTD_DCtx* dctx, const ZSTD_DDict* ddict)` is the key integration function: it transfers dictionary ID, prefix/window pointers, entropy tables, and repeat offsets into the decompression context.
- Internal helpers `ZSTD_loadEntropy_intoDDict()` and `ZSTD_initDDict_internal()` perform dictionary parsing and storage setup.
- Lifecycle APIs implemented here include `ZSTD_createDDict_advanced()`, `ZSTD_createDDict()`, `ZSTD_createDDict_byReference()`, `ZSTD_initStaticDDict()`, `ZSTD_freeDDict()`, `ZSTD_estimateDDictSize()`, `ZSTD_sizeof_DDict()`, and `ZSTD_getDictID_fromDDict()`.

## Control Flow

- Creation begins in `ZSTD_createDDict_advanced()`. It validates the custom allocator pair, allocates the `ZSTD_DDict`, stores the allocator, and calls `ZSTD_initDDict_internal()`.
- `ZSTD_initDDict_internal()` chooses the storage mode. In by-reference mode, or when the input dictionary is null/empty, it keeps `dictContent` pointing at caller-owned bytes and leaves `dictBuffer` null. In by-copy mode, it allocates internal storage and copies the dictionary bytes.
- After storage is set, `ZSTD_initDDict_internal()` seeds `entropy.hufTable[0]` with a default descriptor and then calls `ZSTD_loadEntropy_intoDDict()`.
- `ZSTD_loadEntropy_intoDDict()` distinguishes three cases: raw-content dictionaries, content-only dictionaries without the zstd dictionary magic, and full dictionaries with a magic header. For full dictionaries it reads `dictID`, invokes `ZSTD_loadDEntropy()` to parse Huffman/FSE decode tables, and marks `entropyPresent = 1`.
- `ZSTD_copyDDictParameters()` projects dictionary state into a live `ZSTD_DCtx`. It always sets the dictionary-related window pointers and ID. If entropy tables are available, it enables `litEntropy` and `fseEntropy`, points the DCtx at the precomputed tables, and copies repeat offsets; otherwise it explicitly disables entropy reuse.
- `ZSTD_initStaticDDict()` supports placement construction inside caller-provided aligned memory. It optionally copies dictionary bytes just after the `ZSTD_DDict` object, then reuses `ZSTD_initDDict_internal()` in by-reference mode against that embedded copy.
- Destruction through `ZSTD_freeDDict()` frees the copied dictionary buffer if present and then frees the dictionary object itself.

## Dependencies

- Allocation and memory movement use `allocations.h` and `zstd_deps.h`.
- CPU-specific support is included through `cpu.h`, though this file's visible logic mainly uses decompression-table helpers rather than CPU dispatch directly.
- The file depends on `mem.h`, `fse.h`, `huf.h`, and `zstd_decompress_internal.h` for dictionary magic constants, entropy-table definitions, and `ZSTD_loadDEntropy()`.
- Public-facing type declarations and some function prototypes come from `zstd_ddict.h` and `zstd.h`.
- Optional legacy compatibility is conditionally included through `legacy/zstd_legacy.h` when `ZSTD_LEGACY_SUPPORT` is enabled.

## Integration Points

- `ZSTD_DDict` is the decompression-side analogue of a prepared compression dictionary. Higher-level decompression code can attach it to a `ZSTD_DCtx` to avoid reparsing dictionaries for every frame.
- `ZSTD_copyDDictParameters()` is the practical handoff point to the decompressor core. It wires the dictionary content into the DCtx's history window and points the DCtx at the prepared literal/FSE tables when available.
- The by-reference, by-copy, and static-init variants support several embedding models: caller-owned dictionary memory, heap-owned digested dictionaries, and preallocated arenas.
- Content-only dictionaries are supported intentionally. Even when a buffer is not a standards-conforming zstd dictionary, this code can still expose it as prefix content if the caller allows auto-detection.

## Risks

- Lifetime is the main correctness risk for by-reference dictionaries. The file documents that the referenced bytes must outlive the `ZSTD_DDict`.
- The distinction between raw content, full dictionaries, and auto-detected content-only dictionaries is subtle. Passing `ZSTD_dct_fullDict` with nonconforming bytes correctly hard-fails, but looser modes accept the same bytes as content.
- `ZSTD_copyDDictParameters()` installs table pointers from the `ZSTD_DDict` directly into the live `ZSTD_DCtx`, so use-after-free of the dictionary object would immediately poison decompression state.
- Static initialization requires 8-byte alignment and sufficient buffer size. Callers that get either wrong receive `NULL`, and there is no internal fallback.
- Memory accounting helpers like `ZSTD_estimateDDictSize()` and `ZSTD_sizeof_DDict()` assume the same storage policy chosen at construction; misuse of those estimates in callers could underprovision arenas.

## Test/Build Signals

- This file has clear branch-level behaviors worth testing: by-copy versus by-reference creation, raw-content versus full-dictionary parsing, static initialization alignment checks, and retrieval of zero versus nonzero dictionary IDs.
- The source uses `assert()` heavily for internal assumptions and returns standard zstd errors like `dictionary_corrupted` and `memory_allocation` for external failures.
- The compile-time legacy include is guarded and does not dominate control flow here, so the main build signal is compatibility with the local zstd decompression internals and dictionary format definitions.
- No standalone tests are embedded in the file; the relevant integration signal is successful decompression-context initialization with and without entropy-bearing dictionaries.
