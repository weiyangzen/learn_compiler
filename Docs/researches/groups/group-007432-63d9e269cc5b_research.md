## `sources/mold/third-party/zlib/os400/zlib.inc`
- Purpose: OS/400 ILE RPG400 binding layer for zlib, exposing constants, `z_stream` layout, scalar typedefs, and RPG procedure prototypes for most public APIs.
- Important symbols/configuration: `ZLIB_VERSION`, flush/error/strategy constants, `z_stream` DS, `gzFile`, `z_off_t`/`z_off64_t`, and `LARGE_FILES` conditionals that switch `gzopen/gzseek/gztell/gzoffset` to 64-bit entry points. The header also documents a non-C calling convention quirk: RPG callers must pass `ZLIB_VERSION` and `%size(z_stream)` explicitly to init wrappers because macros are unavailable.
- Dependencies/integration: Directly binds to exported C procedures via `extproc(...)`; this is an ABI-facing adapter rather than an implementation file.
- Risks: The version constants appear stale versus the C headers in this subset (`ZLIB_VERNUM` here is `X'12a0'`, while `zlib.h` says `0x1310`), which is a compatibility hazard for callers relying on version checks. The `z_stream` field layout must exactly match the C ABI; any drift would silently corrupt calls.
- Study notes: Compare this file against `zlib.h` when auditing platform bindings, especially init macro expansion, 64-bit offset selection, and the `z_stream` memory layout.

## `sources/mold/third-party/zlib/test/example.c`
- Purpose: Small end-to-end sample and smoke test covering memory compression, `gz*` file I/O, streaming `deflate/inflate`, full flush recovery, and preset dictionaries.
- Important symbols/configuration: `CHECK_ERR`, sample payload `hello`, dictionary `"hello"`, and conditional `Z_SOLO` allocation hooks. Test helpers exercise `compress/uncompress`, `gzopen/gzread/gzseek/gzgets`, `deflateParams`, `inflateSync`, `deflateSetDictionary`, and `inflateSetDictionary`.
- Dependencies/integration: Depends only on public `zlib.h` plus libc. It is a consumer-facing usage example and regression smoke test for the public API surface.
- Risks: Error handling is intentionally abrupt (`exit(1)`), buffer sizing is simplistic, and the test assumes local filesystem access for `foo.gz`. It validates API behavior, not robustness under adversarial input.
- Study notes: Good first file for understanding the intended lifecycle of `z_stream` and how zlib expects callers to manage `avail_in/avail_out`, finish loops, and dictionary negotiation.

## `sources/mold/third-party/zlib/test/infcover.c`
- Purpose: Coverage-oriented inflate test harness that deliberately drives rare branches and error paths in `inflate.c`, `infback.c`, `inffast.c`, and `inftrees.c`.
- Important symbols/configuration: Custom memory tracker (`mem_setup`, `mem_limit`, `mem_done`), hex decoder `h2b`, generic runner `inf`, and focused suites `cover_support`, `cover_wrap`, `cover_back`, `cover_inflate`, `cover_trees`, `cover_fast`. It defines `ZLIB_INTERNAL` and includes `inftrees.h` and `inflate.h`, then directly manipulates `struct inflate_state`.
- Dependencies/integration: This is tightly coupled to zlib internals, not just public headers. It exists to validate internal state machines and memory-failure handling, including direct calls to `inflate_table()` and forced state mutations.
- Risks: Highly brittle by design; it depends on private struct layout and even overwrites `state->mode` to manufacture impossible states. Any internal refactor can break the test without changing public behavior.
- Study notes: Useful for mapping inflate error codes/messages to exact parser states. Follow `inf()` and `try()` to see how the test injects malformed streams, dictionary paths, and allocation failures.

## `sources/mold/third-party/zlib/test/minigzip.c`
- Purpose: Minimal gzip-like CLI example for compressing/decompressing files or stdio streams using zlib.
- Important symbols/configuration: Platform conditionals for Windows/VMS/RISCOS/MSDOS, optional `USE_MMAP` fast path, `SET_BINARY_MODE`, `GZ_SUFFIX`, and command-line parsing for `-c`, `-d`, `-f`, `-h`, `-r`, and `-1..-9`. Under `Z_SOLO`, it supplies a simplified local `gzFile` implementation built on `deflateInit2`/`inflateInit2`.
- Dependencies/integration: Uses public `gz*` APIs in normal builds and serves as an example consumer/utility. The `Z_SOLO` block demonstrates how gzip file semantics can be layered on raw zlib streams.
- Risks: The file openly states error checking is limited. It unlinks originals after success, and the stdio path closes the passed streams inside `gz_compress`/`gz_uncompress`, which makes repeated `-c` multi-file use a sharp edge. The `Z_SOLO` shim is functionality-reduced versus real `gz*`.
- Study notes: Read this alongside `zlib.h` to see how mode strings map onto gzip strategy/level settings. The `Z_SOLO` branch is also a compact reference for wrapping streaming deflate/inflate around `FILE *`.

## `sources/mold/third-party/zlib/treebuild.xml`
- Purpose: XML build/package manifest for zlib 1.3.1, listing public headers, library metadata, and source-level dependencies.
- Important symbols/configuration: `<package name="zlib" version="1.3.1">`, `<library name="zlib" dlname="z">`, public install headers `zlib.h` and `zconf.h`, and per-source `<depend>` declarations. There is also a commented legacy makefile fragment and an unimplemented inline compiler property.
- Dependencies/integration: Encodes build graph inputs for an external packaging/build system separate from autotools/CMake. It describes which implementation units belong to the library and which headers each consumes.
- Risks: This manifest must be kept in sync with the actual source tree and exported API; drift would cause incomplete or incorrect package builds. The comment “fixme: not implemented yet” signals some properties are advisory only.
- Study notes: Useful when reconstructing the intended library composition or header visibility without scanning the entire tree.

## `sources/mold/third-party/zlib/trees.c`
- Purpose: Core deflate-side Huffman tree builder and block emitter. It decides whether to store, use static trees, or use dynamic trees, and encodes literals/matches into pending output.
- Important symbols/configuration: Static metadata arrays `extra_lbits`, `extra_dbits`, `extra_blbits`, `bl_order`; generated/precomputed tables like `static_ltree`, `static_dtree`, `_dist_code`, `_length_code`, `base_length`, `base_dist`; and major routines `_tr_init`, `_tr_tally`, `_tr_flush_block`, `_tr_stored_block`, `_tr_align`, `build_tree`, `gen_bitlen`, `compress_block`, `detect_data_type`. Compile-time switches include `GEN_TREES_H`, `ZLIB_DEBUG`, `FORCE_STATIC`, `FORCE_STORED`, `NO_INIT_GLOBAL_POINTERS`, and `LIT_MEM`.
- Dependencies/integration: Includes `deflate.h`, and conditionally `trees.h`. This file is an internal compression engine component consumed by `deflate.c`; several `_tr_*` symbols form the internal API that the rest of deflate uses.
- Risks: Table-generation logic and the checked-in `trees.h` must stay consistent. Much correctness depends on subtle invariants around heap order, bit reversal, and pending-buffer overlay assertions; release builds lose many `Assert` checks. Behavior also changes materially under compile-time flags.
- Study notes: The main execution path is `_tr_tally()` collecting frequencies, then `_tr_flush_block()` choosing stored/static/dynamic output, with `build_tree()` and `compress_block()` doing the heavy lifting. `detect_data_type()` is a small but easy-to-miss heuristic affecting metadata.

## `sources/mold/third-party/zlib/trees.h`
- Purpose: Generated header containing precomputed static Huffman trees and distance/length lookup tables used by `trees.c`.
- Important symbols/configuration: `static_ltree`, `static_dtree`, `_dist_code`, `_length_code`, `base_length`, and `base_dist`. The header comment states it is produced with `-DGEN_TREES_H`.
- Dependencies/integration: Consumed when `trees.c` is not generating tables at build time. It depends on the surrounding compilation unit for types like `ct_data`, `uch`, `L_CODES`, and related constants.
- Risks: This is derived data; any change to compression constants or generation logic in `trees.c` requires regeneration. A stale checked-in copy would preserve ABI but break compression correctness.
- Study notes: Best read side-by-side with `tr_static_init()` in `trees.c` to understand how runtime generation maps onto these fixed tables.

## `sources/mold/third-party/zlib/uncompr.c`
- Purpose: Implements the simple buffer-to-buffer decompression helpers `uncompress2()` and `uncompress()` on top of streaming inflate.
- Important symbols/configuration: `uncompress2()` slices `uLong` lengths into `uInt` chunks using `max = (uInt)-1`, initializes a local `z_stream`, and uses a one-byte fallback buffer when `*destLen == 0` to distinguish an empty output buffer from an incomplete stream. Final error mapping converts `Z_STREAM_END` to `Z_OK` and `Z_NEED_DICT` to `Z_DATA_ERROR`.
- Dependencies/integration: Depends only on public `zlib.h`, but defines `ZLIB_INTERNAL` before inclusion. It is part of the convenience API layered over `inflateInit/inflate/inflateEnd`.
- Risks: The caller must already know or overprovision the full uncompressed size; otherwise the API can only report `Z_BUF_ERROR`/`Z_DATA_ERROR` after partial output. The return-code mapping is intentionally simplified and hides dictionary-specific handling from callers.
- Study notes: This is the clearest example of how zlib wraps the streaming engine into single-call convenience APIs while still preserving large-length support beyond `uInt`.

## `sources/mold/third-party/zlib/win32/zlib.def`
- Purpose: Windows module-definition file listing DLL exports.
- Important symbols/configuration: Exports public APIs, large-file variants, checksum combiners, and several semi-internal entry points such as `deflateInit_`, `inflateInit2_`, `inflateUndermine`, `inflateValidate`, `inflateCodesUsed`, and `gzgetc_`. It also exports `gzopen_w` for wide-character Windows paths.
- Dependencies/integration: Controls the Windows shared-library ABI surface independently of headers. Consumers linking against the DLL rely on this list.
- Risks: The export list is broader than the strictly documented API, so internal compatibility pressure is higher on Windows. Any mismatch versus implemented symbols or header declarations will show up as link failures or ABI drift.
- Study notes: Compare this with `zlib.h` and `zlib.map` to see which symbols are intentionally public across platforms and which are platform- or linker-script-specific.

## `sources/mold/third-party/zlib/zconf.h.in`
- Purpose: Configuration template that generates `zconf.h`, defining portability macros, symbol prefixing, calling conventions, fundamental typedefs, and large-file behavior.
- Important symbols/configuration: `Z_PREFIX` renaming of nearly all external/internal identifiers, platform normalization (`MSDOS`, `OS2`, `WIN32`), type setup (`Byte`, `uInt`, `uLong`, `z_size_t`, `z_off_t`, `z_off64_t`), DLL export macros (`ZEXTERN`, `ZEXPORT`, `ZEXPORTVA`), and large-file switches (`Z_LFS64`, `Z_LARGE64`, `Z_WANT64`). It also sets compile-time limits like `MAX_MEM_LEVEL` and `MAX_WBITS`.
- Dependencies/integration: Central configuration hub included by `zlib.h`; it conditionally pulls in libc/system headers and shapes the ABI seen by all consumers.
- Risks: Small macro changes here can rename every symbol or change type widths and calling conventions, so generated `zconf.h` must match the compiled library exactly. The large-file aliasing of plain `gzseek/gztell/gzoffset` to `*64` variants is especially ABI-sensitive.
- Study notes: When debugging cross-platform issues, start here: symbol prefixing, exported calling conventions, and file-offset types are all decided in this template.

## `sources/mold/third-party/zlib/zlib.h`
- Purpose: Public API header for zlib 1.3.1, defining the compression/decompression contract, public structs, constants, function declarations, and macro wrappers.
- Important symbols/configuration: `z_stream`, `gz_header`, `gzFile`, all `Z_*` status/flush/strategy constants, public APIs for deflate/inflate/gz/checksum operations, init macros (`deflateInit`, `inflateInit`, etc.) that expand to underscore-suffixed ABI functions with version/size checks, and large-file aliasing for `gzopen/gzseek/gztell/gzoffset`. It also exposes the minimal `struct gzFile_s` needed for the `gzgetc` macro.
- Dependencies/integration: Includes `zconf.h` and is the canonical consumer-facing header. It defines both the documented public surface and a handful of “undocumented functions” that are still exported.
- Risks: Because many apparent functions are macros, call sites can behave differently in contexts like function pointers or foreign bindings. The exposed partial `gzFile_s` layout exists solely for `gzgetc` and is intentionally not a stable general-purpose struct contract.
- Study notes: The long comments are effectively the API specification. Pair them with `zconf.h.in` for ABI questions and with `uncompr.c`/`example.c` for concrete usage patterns.

## `sources/mold/third-party/zlib/zlib.map`
- Purpose: ELF symbol version script for the shared library.
- Important symbols/configuration: Version nodes from `ZLIB_1.2.0` through `ZLIB_1.2.12`, explicit global symbol additions per release, and a `local` block hiding internal helpers like `inflate_fast`, `inflate_table`, allocation helpers, and `_ *`.
- Dependencies/integration: Used by Unix-like linkers to version exported symbols and preserve backward compatibility across zlib releases.
- Risks: It must stay synchronized with the actual exported implementation and intended public ABI. Accidentally removing a symbol from the right version node or changing visibility would break existing dynamically linked consumers.
- Study notes: This file is a compact changelog of ABI growth. It also shows which “undocumented” symbols were intentionally frozen into the shared-library interface.

## `sources/mold/third-party/zlib/zlib.pc.in`
- Purpose: `pkg-config` template for downstream build integration.
- Important symbols/configuration: Installation variables (`prefix`, `libdir`, `sharedlibdir`, `includedir`), package identity (`Name`, `Description`, `Version`), link flags `-L${libdir} -L${sharedlibdir} -lz`, and include flags `-I${includedir}`.
- Dependencies/integration: Lets consumers discover compiler and linker flags via `pkg-config` after configure-time substitution.
- Risks: The presence of both `libdir` and `sharedlibdir` in `Libs` is unusual and can affect link search order. There is no `Requires.private`, so transitive dependency modeling is intentionally minimal.
- Study notes: This is packaging metadata only, but it matters for how external projects find and link the zlib artifact built from this tree.
