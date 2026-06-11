## `sources/mold/third-party/zlib/contrib/minizip/zip.c`
- Purpose: MiniZip writer implementation for creating/appending ZIP archives, including Zip64 support, optional BZIP2 compression, and legacy PKZIP-style encryption.
- Important symbols: `zip64_internal` owns archive state, `curfile64_info` owns per-entry state, `Write_LocalFileHeader()`, `zipOpenNewFileInZip4_64()`, `zipWriteInFileInZip()`, `zipCloseFileInZipRaw64()`, and `zipClose()` drive the write lifecycle; `LoadCentralDirectoryRecord()` supports append-to-existing ZIP.
- Dependencies/config: relies on `zlib.h`, `zip.h`, `ioapi`-style file callbacks via `zlib_filefunc64_32_def`; feature gates are `NO_ADDFILEINEXISTINGZIP`, `NOCRYPT`, and `HAVE_BZIP2`.
- Integration role: this is the concrete implementation behind the public `zip*` API exported from `zip.h`, and it also contributes ABI-visible Zip64 append behavior and extra-field handling.
- Risks: manual buffer/header construction is error-prone; `zipRemoveExtraInfoBlock()` uses unaligned `short*` reads and trusts extra-field structure; fixed `size_centralExtraFree = 32` limits later Zip64 metadata growth; append logic rejects multi-disk ZIPs and assumes standard EOCD layouts.
- Study notes: trace entry creation through local header -> streaming compression/encryption -> central directory accumulation -> EOCD/Zip64 EOCD emission; the local header is patched after data is written, so Zip64 opt-in at open time is mandatory for oversized entries.

## `sources/mold/third-party/zlib/contrib/minizip/zip.h`
- Purpose: public C API for ZIP archive writing in MiniZip, including raw mode, Zip64 entry creation, custom I/O backends, and optional encryption/compression tuning.
- Important symbols: opaque `zipFile`, `zip_fileinfo`, `tm_zip`, append mode constants, error codes, and the overload ladder from `zipOpen*` / `zipOpenNewFileInZip*` to `zipWriteInFileInZip()`, `zipCloseFileInZip*()`, and `zipClose()`.
- Dependencies/config: includes `zlib.h`, `ioapi.h`, and optionally `bzlib.h` behind `HAVE_BZIP2`; `STRICTZIP` changes `zipFile` from `voidp` to a distinct pointer type.
- Integration role: defines the ABI consumed by callers and mirrored by the Visual Studio `.def` files; the `_64` suffixed APIs expose Zip64-aware paths without replacing older names.
- Risks: API family is large and overlapping, so callers can easily choose a non-Zip64 variant incorrectly; comments explicitly warn that raw mode callers must strip existing Zip64 extra fields themselves before writing.
- Study notes: `zipOpenNewFileInZip4_64()` is the most feature-complete entry point; other open/write helpers are compatibility wrappers around it.

## `sources/mold/third-party/zlib/contrib/puff/Makefile`
- Purpose: minimal build/test harness for the standalone `puff` inflate reference implementation and its coverage-oriented test binary.
- Important symbols/config: `CFLAGS=-O`; targets `puff`, `puft`, `test`, `cov`, `clean`; `cov` drives many crafted byte sequences through `puft` and asserts exact exit codes.
- Dependencies: expects `cc`, `xxd`, `gcov`, and a sample `zeros.raw`; links only local objects, not full zlib.
- Integration role: validates `puff.c` as an independent reference decoder and documents expected failure modes via coverage cases.
- Risks: highly toolchain-specific (`-fprofile-arcs`, `-ftest-coverage`, `gcov`, shell semantics); not portable as a general project build script.
- Study notes: the `cov` target is effectively executable documentation for `puff()`’s positive and negative return codes.

## `sources/mold/third-party/zlib/contrib/puff/puff.c`
- Purpose: compact, specification-oriented DEFLATE decoder intended as a readable/reference inflate, with optional size-scan mode when output is `NIL`.
- Important symbols: `struct state`, `bits()`, `stored()`, `decode()`, `construct()`, `codes()`, `fixed()`, `dynamic()`, and public `puff()`; compile-time switches include `SLOW` and `INFLATE_ALLOW_INVALID_DISTANCE_TOOFAR_ARRR`.
- Dependencies/config: depends only on `setjmp.h` and `puff.h`; uses `setjmp`/`longjmp` for input underrun handling instead of pervasive error plumbing.
- Integration role: stands apart from zlib’s main inflate engine as a small-footprint/reference implementation and a test oracle for DEFLATE semantics.
- Risks: `fixed()` uses a static one-time table init with `virgin`, which is not thread-safe; scan mode can grow `outcnt` without bounds checks beyond `unsigned long`; error signaling is custom and must be interpreted by callers.
- Study notes: this file is rich in format commentary; `dynamic()` is the best place to study canonical Huffman construction and DEFLATE code-length RLE rules, while `codes()` captures the literal/length-distance execution model.

## `sources/mold/third-party/zlib/contrib/puff/puff.h`
- Purpose: tiny public interface for `puff()`.
- Important symbols: `NIL` sentinel for scan/no-output mode and `int puff(unsigned char *dest, unsigned long *destlen, const unsigned char *source, unsigned long *sourcelen)`.
- Dependencies/config: standalone header with no zlib includes; assumes callers provide standard integer-compatible C types.
- Integration role: isolates `puff` as a reusable single-function decoder for tests, tools, or bootstrap environments.
- Risks: API uses `unsigned long` lengths, so caller assumptions about width matter on LLP64/LP64 targets.
- Study notes: behavior details are intentionally deferred to `puff.c`; this header is only the ABI surface.

## `sources/mold/third-party/zlib/contrib/puff/pufftest.c`
- Purpose: CLI example/test driver for `puff()`, including scan-only mode, optional output emission, and deliberate undersized-output failure mode.
- Important symbols: `bythirds()` growth heuristic, `load()` for whole-file/stdin ingestion, and `main()` argument handling for `-w`, `-f`, and numeric skip offsets.
- Dependencies/config: depends on `puff.h`, stdio/stdlib, and on Windows switches stdout to binary via `SET_BINARY_MODE`.
- Integration role: demonstrates the intended two-pass usage of `puff()` by first scanning for output size and then optionally allocating/outputting decompressed bytes.
- Risks: `while (arg = *++argv, --argc)` relies on comma-expression idiom; second `puff()` call ignores its return value; whole-input buffering is simple but not suitable for large streams.
- Study notes: useful for understanding `puff()` contract details, especially that successful scan mode returns actual decompressed length through `destlen`.

## `sources/mold/third-party/zlib/contrib/testzlib/testzlib.c`
- Purpose: Windows-only benchmarking/demo tool for zlib deflate/inflate throughput and correctness on a file.
- Important symbols: timing helpers around `QueryPerformanceCounter`, `GetTickCount`, and `RDTSC`; `ReadFileMemory()` loads the file; `main()` compresses and inflates in block-sized chunks.
- Dependencies/config: hard depends on `windows.h` and Windows integer/timing APIs; uses `min()` and inline assembly or `__rdtsc` depending on target architecture.
- Integration role: not library code, but a perf/regression aid for zlib behavior under chunked streaming APIs.
- Risks: no cleanup of allocated buffers before exit; limited portability; assumes x86/x64 timing primitives or degrades to zeroed stubs; does not rigorously check zlib return codes from init/end paths.
- Study notes: the compression loop shows streaming `deflate(..., Z_SYNC_FLUSH)` until the final `Z_FINISH`, while decompression mirrors chunked `inflate(..., Z_SYNC_FLUSH)`.

## `sources/mold/third-party/zlib/contrib/untgz/Makefile`
- Purpose: simple build script for the `untgz` utility against the local zlib static library.
- Important symbols/config: `CC=cc`, `CFLAGS=-g`, `untgz` target links `../../libz.a`, and `../../libz.a` is built by running top-level `./configure; make`.
- Dependencies: assumes a Unix-like shell, make, compiler, and a buildable zlib tree two directories up.
- Integration role: couples the contrib extractor to the in-tree zlib build rather than an installed system library.
- Risks: recursive `configure; make` inside a dependency is blunt and non-incremental; portability is limited.
- Study notes: this file documents include/link expectations for `untgz.c`: `-I../..` for headers and `-L../.. -lz` for the archive.

## `sources/mold/third-party/zlib/contrib/untgz/untgz.c`
- Purpose: gzip-compressed tar lister/extractor with basic wildcard matching and metadata restoration.
- Important symbols: tar constants/types (`struct tar_header`, `union tar_buffer`), archive helpers `TGZfname()`, `getoct()`, `makedir()`, `tar()`, and attribute tracking via `struct attr_item`.
- Dependencies/config: uses `gzopen/gzread/gzclose` from zlib plus platform-specific filesystem/time APIs; `_WIN32` branches redefine `mkdir`, `access`, `chmod`, and use Win32 file time conversion.
- Integration role: example utility showing zlib `gz*` APIs applied to a higher-level container format rather than raw DEFLATE.
- Risks: pathname handling is permissive and does not sanitize traversal paths; GNU long-name support only accepts names that fit one tar block; `ExprMatch()` is ad hoc globbing, not regex despite the comment; many parse failures simply flip to `TGZ_INVALID`.
- Study notes: `tar()` interleaves tar-header parsing with gz block reads and delays chmod/mtime restoration until the end so directories can be created before metadata is finalized.

## `sources/mold/third-party/zlib/contrib/vstudio/vc10/zlibvc.def`
- Purpose: module-definition file fixing the exported symbol set and ordinals for the Visual Studio 2010 zlib/minizip DLL build.
- Important symbols/config: exports core zlib APIs, MiniZip unzip/zip APIs, Win32 filefunc helpers, and newer CRC/combine/gz APIs up through ordinals `176`-`178`; `VERSION 1.3.1`.
- Dependencies: tied to Windows DLL tooling and to the exact presence of named functions in the linked objects.
- Integration role: preserves ABI compatibility by pinning ordinals, including legacy MiniZip entries and Zip64 variants.
- Risks: any mismatch between implementation and this export list breaks DLL linking/compatibility; comments show historical accretion, so omissions/additions must be managed carefully.
- Study notes: compare against `zip.h` to see which MiniZip writer functions are exported and which internal helpers are intentionally hidden.

## `sources/mold/third-party/zlib/contrib/vstudio/vc11/zlibvc.def`
- Purpose: Visual Studio 2012-era export map for the same zlib/minizip DLL ABI.
- Important symbols/config: content matches the other `zlibvc.def` files, including ordinal assignments for zlib core, MiniZip, Zip64, gzfile, and CRC combination APIs.
- Dependencies: Windows linker `.def` consumption; requires implementation parity with exported names.
- Integration role: version-specific IDE directory, but ABI intent is stable across toolset generations.
- Risks: duplication across many `vc*` directories increases maintenance risk if one file diverges silently.
- Study notes: there is no visible per-toolset variation here beyond file placement.

## `sources/mold/third-party/zlib/contrib/vstudio/vc12/zlibvc.def`
- Purpose: Visual Studio 2013-era DLL export definition for zlib/minizip.
- Important symbols/config: same ordinalized export surface as sibling `.def` files, with `VERSION 1.3.1` and MiniZip Zip64 writer/reader entries included.
- Dependencies: Windows/MSVC DLL build process.
- Integration role: ABI contract file rather than executable logic.
- Risks: exported ordinals are part of the binary interface; accidental renumbering or drift would be a breaking change.
- Study notes: useful as a binary-surface inventory for what this zlib fork exposes publicly on Windows.

## `sources/mold/third-party/zlib/contrib/vstudio/vc14/zlibvc.def`
- Purpose: Visual Studio 2015-era export definition for the zlib DLL.
- Important symbols/config: exports the same broad API surface, including `zipOpenNewFileInZip4_64`, `crc32_combine_*`, and `gzfread/gzfwrite`.
- Dependencies: Windows linker and matching object/library symbols.
- Integration role: keeps the Windows binary surface stable across toolset upgrades.
- Risks: file duplication means ABI edits must be synchronized manually across all `vc*` directories.
- Study notes: presence of MiniZip and `fill_win32_filefunc64*` exports shows this DLL is meant to bundle contrib functionality, not just core zlib.

## `sources/mold/third-party/zlib/contrib/vstudio/vc17/zlibvc.def`
- Purpose: Visual Studio 2022-era export map for zlib/minizip.
- Important symbols/config: still declares `VERSION 1.3.1` and the same ordinal table as earlier toolsets.
- Dependencies: Windows DLL build/link pipeline.
- Integration role: newest visible VS toolset packaging of the same ABI.
- Risks: the unchanged list suggests compatibility is prioritized over pruning, so deprecated-but-exported symbols likely remain frozen.
- Study notes: compare with source exports when investigating Windows-specific symbol availability rather than relying on headers alone.

## `sources/mold/third-party/zlib/contrib/vstudio/vc9/zlibvc.def`
- Purpose: Visual Studio 2008-era export definition for the zlib DLL.
- Important symbols/config: same core/minizip/Zip64 export surface and ordinals as later VS directories.
- Dependencies: MSVC/Windows DLL tooling.
- Integration role: preserves backward-compatible export naming/ordinal behavior for older Windows toolchains.
- Risks: maintaining identical ABI files across old/new toolsets is repetitive and easy to desynchronize.
- Study notes: this file reinforces that ABI stability is handled outside headers through `.def` files.

## `sources/mold/third-party/zlib/crc32.c`
- Purpose: optimized CRC-32 implementation with bytewise fallback, braided multiword processing, optional ARM CRC instructions, dynamic/static table generation, and CRC-combine operators.
- Important symbols/config: compile-time tuning via `N`, `W`, `DYNAMIC_CRC_TABLE`, `MAKECRCH`, `ARMCRC32`; core helpers `multmodp()`, `x2nmodp()`, `make_crc_table()`, `get_crc_table()`, `crc32_z()`, `crc32_combine*()`.
- Dependencies: includes `zutil.h`; when `DYNAMIC_CRC_TABLE` is enabled it may use C11 atomics, otherwise a non-thread-safe fallback `once()`; `MAKECRCH` turns the file into a table generator executable.
- Integration role: performance-critical checksum engine for zlib and related callers, plus the exported table accessor used by some asm paths and MiniZip encryption support.
- Risks: dynamic-table fallback without atomics is explicitly not thread-safe; architecture-specific paths depend on compile-time feature macros rather than runtime probing; the braided path is highly macro/endianness dependent and harder to audit.
- Study notes: read in three layers: polynomial math (`multmodp`, combine ops), table generation (`make_crc_table`, `braid`), then hot-path execution (`crc32_z` little/big-endian branches or ARM intrinsic-assembly path).
