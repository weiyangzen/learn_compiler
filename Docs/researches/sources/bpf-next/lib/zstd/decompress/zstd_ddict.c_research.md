# Research: sources/bpf-next/lib/zstd/decompress/zstd_ddict.c

Source group: `group-003993-91f0067642fd`
Grouped report: `Docs/researches/groups/group-003993-91f0067642fd_research.md`

## `sources/bpf-next/lib/zstd/decompress/zstd_ddict.c`
Purpose: owns the decompression dictionary object (`ZSTD_DDict`) and all logic that parses, stores, and transfers pre-digested dictionary state into a decompression context.

Important symbols/configuration:
- `struct ZSTD_DDict_s`: stores raw/copied dictionary bytes, size, parsed entropy tables, `dictID`, presence flag, and allocator.
- Accessors: `ZSTD_DDict_dictContent()`, `ZSTD_DDict_dictSize()`, `ZSTD_getDictID_fromDDict()`.
- Initialization path: `ZSTD_initDDict_internal()` plus `ZSTD_loadEntropy_intoDDict()`.
- Constructors: `ZSTD_createDDict_advanced()`, `ZSTD_createDDict()`, `ZSTD_createDDict_byReference()`, `ZSTD_initStaticDDict()`.
- Destruction/sizing: `ZSTD_freeDDict()`, `ZSTD_estimateDDictSize()`, `ZSTD_sizeof_DDict()`.
- Context transfer: `ZSTD_copyDDictParameters()` installs prefix/dictionary window pointers and entropy tables into `ZSTD_DCtx`.

Dependencies:
- Memory allocation helpers, low-level memory ops, CPU/HUF/FSE types, and `zstd_decompress_internal.h`.
- Uses `ZSTD_loadDEntropy()` from decompression code to parse entropy tables out of full dictionaries.

Integration role:
- Precomputes reusable decompression dictionary state so per-frame startup can avoid reparsing.
- Supports by-copy, by-reference, and static-buffer variants, which matters for kernel-style environments and caller lifetime constraints.
- `ZSTD_copyDDictParameters()` is the bridge from stored dictionary metadata to active decode context state.

Risks:
- By-reference dictionaries require caller-managed lifetime; misuse will leave dangling pointers in `ZSTD_DDict` and later `ZSTD_DCtx`.
- `dictContentType` changes validation behavior: `fullDict` rejects non-conformant content, while auto/raw modes may accept it as plain prefix bytes.
- Static initialization relies on alignment and exact workspace sizing.

Study notes:
- The essential split is “raw content dictionary” vs “full zstd dictionary with entropy tables.”
- `entropy.hufTable[0]` is preseeded before parsing; that initialization is easy to miss but required for valid HUF table state.
- `ZSTD_copyDDictParameters()` shows exactly which `ZSTD_DCtx` fields a dictionary influences.
