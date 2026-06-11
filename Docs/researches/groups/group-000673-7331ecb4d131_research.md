## `sources/binutils-gdb/zlib/inftrees.c`
- Purpose: implements `inflate_table()`, which converts canonical Huffman code lengths into lookup tables used by inflate-side decoders.
- Important symbols/configuration: `MAXBITS` is 15; local `count[]` and `offs[]` build length histograms and symbol order; `lbase/lext` and `dbase/dext` map length/distance symbols to base values plus extra-bit counts; `inflate_copyright[]` is intentionally kept link-visible.
- Dependencies/integration: includes `zutil.h` and `inftrees.h`; uses `code`, `codetype`, `ENOUGH_LENS`, and `ENOUGH_DISTS`; this is the table builder consumed by inflate paths referenced in comments (`inflate.c`, `infback.c`).
- Risks/study notes: caller must guarantee `lens[]` entries are within `0..MAXBITS`; returns `-1` for over-subscribed/incomplete trees and `1` if the provided table arena is too small; logic around `root/drop/curr/low` is the key to understanding root-table vs sub-table layout.

## `sources/binutils-gdb/zlib/inftrees.h`
- Purpose: internal header for inflate decode-table construction; explicitly not public API.
- Important symbols/configuration: `code` is the 4-byte decode-table entry format with `op`, `bits`, and `val`; `codetype` distinguishes code-length trees (`CODES`), literal/length trees (`LENS`), and distance trees (`DISTS`).
- Dependencies/integration: declares `inflate_table()` for internal inflate code; defines `ENOUGH_LENS`, `ENOUGH_DISTS`, and `ENOUGH` sizing constants that constrain caller-allocated decode-table storage.
- Risks/study notes: comments encode ABI-relevant semantics of `op` bit patterns; the `ENOUGH_*` constants are tightly coupled to root table sizes used elsewhere, so changing root bits without recalculating these values breaks safety checks.

## `sources/binutils-gdb/zlib/minigzip.c`
- Purpose: example CLI that mimics a minimal subset of `gzip`/`gunzip` behavior on top of zlib’s `gz*` API.
- Important symbols/configuration: `GZ_SUFFIX`, `BUFLEN`, `MAX_NAME_LEN`, `SET_BINARY_MODE`, optional `USE_MMAP`, and `outmode` (`"wb6 "` plus strategy/level edits from flags) control behavior; `error()`, `gz_compress()`, `gz_uncompress()`, `file_compress()`, and `file_uncompress()` are the main helpers.
- Dependencies/integration: depends on public `zlib.h`, stdio, platform-specific file APIs, and optionally `mmap`; exercises `gzopen/gzdopen/gzread/gzwrite/gzclose/gzerror`.
- Risks/study notes: intentionally limited error handling and filename handling; unconditionally unlinks originals after successful conversion; `file_uncompress()` strips suffix with `outfile[len-3] = '\0'`, which matches `.gz` length but is brittle for platform-specific suffix variants like `-gz`.

## `sources/binutils-gdb/zlib/nintendods/Makefile`
- Purpose: cross-build recipe for producing `lib/libz.a` for Nintendo DS via `devkitARM`.
- Important symbols/configuration: requires `DEVKITARM`; includes `$(DEVKITARM)/ds_rules`; sets ARM9/thumb flags (`-march=armv5te`, `-mtune=arm946e-s`, `-mthumb-interwork`), exports `OUTPUT`, `VPATH`, `INCLUDE`, and object lists.
- Dependencies/integration: scans `../../` for zlib C/C++/asm sources, copies headers into a local `include/`, links against `LIBNDS`, and recurses into `build/` using the same Makefile.
- Risks/study notes: source discovery is broad (`../../*.c`), so unexpected files in the parent tree affect builds; library output is hardcoded to `lib/libz.a`; header copying is flat and assumes no name conflicts.

## `sources/binutils-gdb/zlib/old/os2/zlib.def`
- Purpose: OS/2 module-definition file describing exported zlib symbols for shared-library builds.
- Important symbols/configuration: `LIBRARY Z`, OS/2 segment attributes (`CODE PRELOAD MOVEABLE DISCARDABLE`, `DATA PRELOAD MOVEABLE MULTIPLE`), and a fixed `EXPORTS` list.
- Dependencies/integration: encodes the shared-library ABI boundary for OS/2 consumers, including core stream APIs, `gz*` helpers, and some internal-entry-point-style compatibility exports like `deflateInit_` and `inflateSyncPoint`.
- Risks/study notes: export list reflects an older API surface and omits newer symbols visible in newer `.def` files; ABI changes here require coordination with OS/2 link/load expectations.

## `sources/binutils-gdb/zlib/os400/make.sh`
- Purpose: IBM OS/400 build/install script replacing `make`; creates libraries, source files, modules, binding directories, and service programs from zlib sources.
- Important symbols/configuration: tunables at top (`TARGETLIB`, `STATBNDDIR`, `DYNBNDDIR`, `SRVPGM`, `IFSDIR`, `TGTCCSID`, `DEBUG`, `OPTIMIZE`, `TGTRLS`); helper functions `action_needed()`, `make_module()`, `db2_name()`, and `copy_hfile()`.
- Dependencies/integration: parses `treebuild.xml` to discover sources and header dependencies; uses OS/400 `system` commands like `CRTCMOD`, `CRTBNDDIR`, `CRTSRVPGM`, `CPY`, and `CRTDUPOBJ`; installs headers into both DB2 library members and IFS symlinks.
- Risks/study notes: heavily dependent on OS/400 command semantics and XML format stability; incremental rebuild logic depends on `treebuild.xml` dependency extraction via `sed`; header rewriting with `#pragma enum(int)` shows ABI adaptation for RPG/C interoperability.

## `sources/binutils-gdb/zlib/os400/zlib.inc`
- Purpose: ILE RPG include file exposing zlib constants, data structures, and procedure prototypes to OS/400 RPG code.
- Important symbols/configuration: hardcodes version constants (`ZLIB_VERSION '1.3.1'`), zlib status/flush/compression constants, `z_stream` DS layout, pointer-like aliases (`gzFile`, `gz_headerp`), and large sets of `PR` prototypes mapping to `extproc(...)`.
- Dependencies/integration: acts as the non-C ABI layer for the OS/400 port; comments note RPG callers must pass explicit version string and stream size for macro-based init APIs (`inflateInit`, `deflateInit`, etc.).
- Risks/study notes: this file is ABI-sensitive because structure layout and integer widths must match C headers; it exposes many advanced/internal functions (`inflateUndermine`, `inflateCodesUsed`, `deflateResetKeep`), so drift from upstream headers is a maintenance hazard.

## `sources/binutils-gdb/zlib/test/example.c`
- Purpose: functional example/test program covering common zlib usage patterns in memory, streaming, gzip-file I/O, flush recovery, and preset dictionaries.
- Important symbols/configuration: `CHECK_ERR` abort macro; sample payload `hello`; shared `zalloc/zfree`; test functions cover `compress/uncompress`, `gz*`, small-buffer `deflate/inflate`, `deflateParams`, `inflateSync`, and dictionary APIs.
- Dependencies/integration: uses only public `zlib.h`; doubles as regression/demo coverage for library consumers and build/test environments.
- Risks/study notes: success criteria are mostly `printf`/`exit(1)` assertions, not formal harness results; buffer sizes are intentionally generous; `Z_SOLO` disables `gz*` and `compress/uncompress` portions, so behavior coverage changes substantially by build config.

## `sources/binutils-gdb/zlib/test/infcover.c`
- Purpose: coverage-oriented white-box test for inflate internals, including error paths and memory-failure scenarios not reachable from black-box tests.
- Important symbols/configuration: defines custom allocation tracker (`mem_zone`, `mem_item`, `mem_setup()/mem_limit()/mem_done()`), hex decoder `h2b()`, generic inflate driver `inf()`, raw/block-level probes `try()`, and dedicated coverage groups (`cover_support`, `cover_wrap`, `cover_back`, `cover_inflate`, `cover_trees`, `cover_fast`).
- Dependencies/integration: includes public `zlib.h` plus internal `inftrees.h` and `inflate.h` under `#define ZLIB_INTERNAL`; directly manipulates `struct inflate_state` and calls `inflate_table()` to hit internal branches.
- Risks/study notes: this test intentionally depends on internal data structures and error strings, so it is fragile across internal refactors; good file to study for inflate state-machine edge cases and for which invariants upstream considers important.

## `sources/binutils-gdb/zlib/test/minigzip.c`
- Purpose: test/example `minigzip` variant, updated beyond the top-level example and able to emulate `gz*` behavior under `Z_SOLO`.
- Important symbols/configuration: same CLI structure as the top-level `minigzip.c`, plus `_MSC_VER` `snprintf` compatibility and a `Z_SOLO` implementation of `gzFile`, `gzopen/gzdopen/gzread/gzwrite/gzclose/gzerror` built from raw `deflate`/`inflate`.
- Dependencies/integration: public `zlib.h` only; under `Z_SOLO`, this file provides its own miniature gzip stream wrapper so the example remains buildable without full `gz*` support.
- Risks/study notes: `Z_SOLO` fallback is intentionally simplified and not a full replacement for production `gz*`; this file is useful for understanding the minimal contract the example actually needs from gzip wrappers.

## `sources/binutils-gdb/zlib/treebuild.xml`
- Purpose: declarative package/build manifest listing zlib library metadata, install headers, source files, and per-source header dependencies.
- Important symbols/configuration: `<package name="zlib" version="1.3.1">`, one `<library>` with `dlversion`/`dlname`, public headers `zlib.h` and `zconf.h`, and explicit `<source>` entries with `<depend>` elements.
- Dependencies/integration: consumed by the OS/400 build script to discover sources and rebuild triggers; also documents the internal source/header graph for core deflate/inflate compilation units.
- Risks/study notes: manifest is incomplete for the whole repository subset and only covers core library sources, not tests/examples/ports; build tooling that scrapes it is format-sensitive.

## `sources/binutils-gdb/zlib/trees.c`
- Purpose: core deflate-side Huffman-tree builder and block emitter for stored, static-Huffman, and dynamic-Huffman blocks.
- Important symbols/configuration: tables `extra_lbits`, `extra_dbits`, `extra_blbits`, `bl_order`; static-tree descriptors; bit I/O helpers `send_bits`, `bi_flush`, `bi_windup`; tree builders `gen_codes`, `gen_bitlen`, `build_tree`, `build_bl_tree`; public internal entry points `_tr_init`, `_tr_stored_block`, `_tr_flush_bits`, `_tr_align`, `_tr_flush_block`, `_tr_tally`.
- Dependencies/integration: includes `deflate.h`; depends on `ct_data`, `deflate_state`, block-type constants, and generated/static lookup tables from `trees.h` unless building with `GEN_TREES_H`; drives how `deflate.c` serializes token buffers into DEFLATE bitstreams.
- Risks/study notes: this file is central to format correctness and compression ratio; logic around overflow repair in `gen_bitlen()` and encoding choice in `_tr_flush_block()` is high-value study material; many behaviors are compile-time configurable (`ZLIB_DEBUG`, `FORCE_STATIC`, `FORCE_STORED`, `NO_INIT_GLOBAL_POINTERS`, `GEN_TREES_H`).

## `sources/binutils-gdb/zlib/trees.h`
- Purpose: generated header containing precomputed static Huffman trees and length/distance code lookup tables used by deflate.
- Important symbols/configuration: `static_ltree`, `static_dtree`, `_dist_code`, `_length_code`, `base_length`, and `base_dist`; comments say it is auto-created with `-DGEN_TREES_H`.
- Dependencies/integration: included by `trees.c` on normal ANSI builds instead of regenerating tables at startup; values must match the DEFLATE canonical static tree definition and length/distance coding rules.
- Risks/study notes: generated data is effectively ABI/format-critical; editing by hand is unsafe; best studied alongside `tr_static_init()` in `trees.c`, which is the source of truth for regeneration.

## `sources/binutils-gdb/zlib/uncompr.c`
- Purpose: implements buffer-to-buffer decompression helpers `uncompress2()` and compatibility wrapper `uncompress()`.
- Important symbols/configuration: `uncompress2()` manages an internal `z_stream`, chunks `avail_in/avail_out` using `uInt max = (uInt)-1`, and uses a one-byte fallback buffer when caller passes `*destLen == 0` so incomplete streams can still be detected.
- Dependencies/integration: depends only on public inflate API from `zlib.h`; provides the simplest non-streaming decompression surface for callers that already know output bounds.
- Risks/study notes: caller must provision a large-enough destination and preserve accurate `*sourceLen`; the return mapping intentionally collapses `Z_NEED_DICT` to `Z_DATA_ERROR`; good file for understanding how zlib wraps streaming APIs into convenience functions.

## `sources/binutils-gdb/zlib/win32/zlib.def`
- Purpose: Windows module-definition file listing exported symbols for the zlib DLL.
- Important symbols/configuration: export set includes core APIs, advanced stream APIs, utility and large-file APIs, checksum combiners, and several internal/compatibility entry points (`deflateInit_`, `inflateBackInit_`, `gzgetc_`, `inflateValidate`, `inflateCodesUsed`, `gzopen_w`).
- Dependencies/integration: defines the Windows shared-library ABI surface independent of headers; must stay aligned with calling-convention and DLL build settings in `zconf.h`.
- Risks/study notes: export list is broader and newer than the OS/2 `.def`; removing or renaming entries is an ABI break even if C headers still compile.

## `sources/binutils-gdb/zlib/zconf.h`
- Purpose: concrete zlib configuration header controlling symbol names, portability shims, types, calling conventions, and large-file support.
- Important symbols/configuration: `Z_PREFIX` remaps all public and internal symbol names; platform normalization macros (`MSDOS`, `OS2`, `WIN32`, `SYS16BIT`); type and calling-convention definitions (`Byte`, `uLong`, `z_off_t`, `ZEXPORT`, `ZEXTERN`, `FAR`); feature toggles for `Z_SOLO`, `MAX_WBITS`, `MAX_MEM_LEVEL`, `ZLIB_DLL`, `ZLIB_WINAPI`, `_LARGEFILE64_SOURCE`, `_FILE_OFFSET_BITS`.
- Dependencies/integration: included transitively by most zlib sources through `zlib.h`; controls both source compatibility and ABI details across platforms; contains MVS linker-name pragmas for long symbol mapping.
- Risks/study notes: this is one of the highest-impact configuration files in the library; small macro changes can alter symbol names, structure-visible types, DLL import/export behavior, or file-offset ABI; compare with `zconf.h.in` to distinguish generated/template intent from checked-in configuration.

## `sources/binutils-gdb/zlib/zconf.h.in`
- Purpose: template form of `zconf.h`, intended for configure-time processing while retaining the same portability and ABI-control content.
- Important symbols/configuration: same macro surface as `zconf.h`, including `Z_PREFIX`, platform detection, type aliases, large-file logic, and DLL/export settings; comments indicate some macros “may be set to #if 1 by ./configure”.
- Dependencies/integration: source for generated or configured headers in build systems that rewrite feature tests; downstream tooling should treat it as build input, not the installed public header.
- Risks/study notes: differences between this file and `zconf.h` matter because they reveal what is expected to be configurable vs fixed; if porting build machinery, this is the file to inspect first for autoconf substitution expectations.
