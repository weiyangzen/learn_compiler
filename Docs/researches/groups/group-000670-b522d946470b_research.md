## `sources/binutils-gdb/zlib/contrib/minizip/unzip.h`
- Purpose: public MiniZip unzip API for browsing ZIP central directories, opening members, reading decompressed/raw member data, and supporting Zip64 offsets/sizes.
- Important symbols: `unzFile` opaque handle; status codes like `UNZ_OK`, `UNZ_BADZIPFILE`, `UNZ_CRCERROR`; metadata structs `tm_unz`, `unz_global_info{,64}`, `unz_file_info{,64}`, `unz_file_pos`, `unz64_file_pos`.
- API surface: open/close (`unzOpen*`, `unzClose`), directory navigation (`unzGoToFirstFile`, `unzGoToNextFile`, `unzLocateFile`), metadata (`unzGetGlobalInfo*`, `unzGetCurrentFileInfo*`), data access (`unzOpenCurrentFile*`, `unzReadCurrentFile`, `unzCloseCurrentFile`), random-position helpers (`unzGetOffset*`, `unzSetOffset*`), and GDAL-added `unzGetCurrentFileZStreamPos64`.
- Dependencies/config: requires `zlib.h` and `ioapi.h`; optional `bzlib.h` under `HAVE_BZIP2`; `STRICTUNZIP`/`STRICTZIPUNZIP` switch the handle from `voidp` to a stricter opaque pointer type.
- Integration role: stable ABI contract used by callers and Windows export defs; 32-bit and 64-bit entry points coexist for compatibility.
- Risks/study notes: many APIs expose caller-managed buffers and lengths, so truncation/size mismatches are a primary misuse risk; comments note Windows Unicode path handling via `void *` in `unzOpen64`, which matters for callback-backed I/O adapters.

## `sources/binutils-gdb/zlib/contrib/minizip/zip.c`
- Purpose: MiniZip writer implementation for creating/appending ZIP archives, including Zip64, optional bzip2 compression, optional classic ZIP crypto, and central directory reconstruction.
- Important internals: `zip64_internal` is the archive state; `curfile64_info` tracks the current member’s stream, CRC, header offsets, Zip64 state, and encryption header; `linkedlist_data` buffers central-directory records in memory until archive close.
- Key workflows: `zipOpen3()` opens/create/append archive and optionally loads an existing central directory; `zipOpenNewFileInZip4_64()` builds local and central headers and initializes compression; `zipWriteInFileInZip()` streams data through deflate/bzip2/raw copy; `zipCloseFileInZipRaw64()` finalizes sizes/CRC and patches headers; `zipClose()` writes buffered central directory plus EOCD/Zip64 EOCD records.
- Dependencies/config: uses `zlib.h`, `zip.h`, `ioapi` callbacks via `zlib_filefunc64_32_def`; `HAVE_BZIP2` enables `BZ2_bzCompress*`; `NOCRYPT` strips PKZIP encryption support; `NO_ADDFILEINEXISTINGZIP` removes append-to-existing behavior.
- Integration role: implementation behind `zip.h` APIs and exported `zip*` symbols in the Visual Studio `.def` files; also interoperates with `crypt.h` and callback-based filesystem abstractions.
- Risks: central directory is accumulated in heap blocks, so large append operations scale memory with entry metadata; thread safety is absent; raw mode depends on callers stripping old Zip64 extra blocks correctly (`zipRemoveExtraInfoBlock()`); header patch-back logic is fragile if offsets exceed 32-bit but `zip64` was not requested.
- Study notes: central directory discovery is done by backward signature scans (`zip64local_SearchCentralDir*`); the code treats self-extracting archives via `add_position_when_writing_offset`; Zip64 local-header extra info is written eagerly and patched later.

## `sources/binutils-gdb/zlib/contrib/minizip/zip.h`
- Purpose: public MiniZip writer API for creating ZIP archives and members, with progressive variants for raw mode, compression tuning, encryption, version fields, and Zip64.
- Important symbols: opaque `zipFile`; status codes `ZIP_OK`, `ZIP_PARAMERROR`, `ZIP_BADZIPFILE`; metadata structs `tm_zip` and `zip_fileinfo`; append modes `APPEND_STATUS_CREATE`, `CREATEAFTER`, `ADDINZIP`.
- API surface: archive open (`zipOpen*`), member open (`zipOpenNewFileInZip*` family), data write (`zipWriteInFileInZip`), member/archive close (`zipCloseFileInZip*`, `zipClose`), and extra-field cleanup helper `zipRemoveExtraInfoBlock`.
- Dependencies/config: requires `zlib.h` and `ioapi.h`; optional `bzlib.h` via `HAVE_BZIP2`; `STRICTZIP`/`STRICTZIPUNZIP` tighten the handle type.
- Integration role: ABI-facing declaration layer matched by `zip.c` and exported by Windows `.def` files; callers choose older 32-bit-compatible entry points or Zip64-aware variants without changing handle type.
- Risks/study notes: API contracts push format correctness to callers in several places, especially raw mode CRC/size arguments and `zip64` selection; the layered `_2/_3/_4/_64` variants are mostly parameter-expansion shims, so `zipOpenNewFileInZip4_64()` is the implementation focal point.

## `sources/binutils-gdb/zlib/contrib/puff/Makefile`
- Purpose: tiny build/test harness for the standalone `puff` inflater example and its coverage mode.
- Important targets: `puff` builds `puff.o` + `pufftest.o`; `puft` adds `-fprofile-arcs -ftest-coverage`; `cov` drives a long set of crafted malformed/raw inputs through `puft`; `clean` removes binaries, objects, and coverage files.
- Dependencies/config: default `CFLAGS=-O`; assumes `cc`, `xxd`, and `gcov` are available; `zeros.raw` is used by `test` and `cov`.
- Integration role: not part of library build, but documents intended standalone compilation and exercises most decoder error paths.
- Risks/study notes: the coverage target is shell/tooling sensitive and Unix-centric; its explicit expected exit codes mirror `puff()`’s error taxonomy and are useful when studying decoder behavior.

## `sources/binutils-gdb/zlib/contrib/puff/puff.c`
- Purpose: compact reference-quality DEFLATE inflater emphasizing clarity and small size over speed, with a scanning mode to compute output size without emitting bytes.
- Important symbols: `struct state` tracks bit/input/output state plus `jmp_buf`; core helpers are `bits()`, `stored()`, `decode()`, `construct()`, `codes()`, `fixed()`, `dynamic()`, and exported `puff()`.
- Algorithm notes: builds canonical Huffman decode tables from code lengths; supports stored, fixed-Huffman, and dynamic-Huffman blocks; `setjmp`/`longjmp` handle out-of-input during bit decoding without deeply threading error returns.
- Dependencies/config: only includes `<setjmp.h>` and `puff.h`; `SLOW` selects the simpler decoder; `INFLATE_ALLOW_INVALID_DISTANCE_TOOFAR_ARRR` changes invalid-distance handling to synthesize zeros instead of erroring.
- Integration role: standalone educational/reference inflater and minimal bootstrap alternative to full zlib `inflate()`, paired with `pufftest.c`.
- Risks: `fixed()` uses static one-time table initialization and is explicitly not thread-safe; error handling depends on non-local jumps; output-buffer exhaustion returns positive status without partial retry support beyond restarting from the beginning.
- Study notes: comments are effectively format documentation for RFC 1951; `construct()`’s positive/negative return convention is central to understanding how incomplete versus oversubscribed Huffman sets are handled.

## `sources/binutils-gdb/zlib/contrib/puff/puff.h`
- Purpose: minimal public interface for the standalone `puff()` inflater.
- Important symbols: `NIL` sentinel for “size scan only” mode; `int puff(unsigned char *dest, unsigned long *destlen, const unsigned char *source, unsigned long *sourcelen)`.
- Dependencies/config: no includes besides whatever the includer needs for standard integer widths; intentionally tiny header.
- Integration role: shared by `puff.c` and `pufftest.c`; keeps the example decoupled from the broader zlib headers.
- Risks/study notes: parameter comments still describe pointer semantics in old zlib style; callers must understand that `dest == NIL` switches modes and that lengths are in/out parameters.

## `sources/binutils-gdb/zlib/contrib/puff/pufftest.c`
- Purpose: command-line example/test driver for `puff()`, including scan-only, write-output, skip-header, and deliberate short-output coverage modes.
- Important symbols: `bythirds()` growth heuristic for input buffer reallocations, `load()` file/stdin reader, `main()` argument parser handling `-w`, `-f`, and numeric skip offsets.
- Dependencies/config: uses stdio/stdlib and `puff.h`; on DOS/OS2/Windows/Cygwin it switches stdout to binary mode via `SET_BINARY_MODE`.
- Integration role: practical demonstration of the two-pass `puff()` usage pattern: first call with `NIL` to learn decompressed size, second call with allocated output to emit bytes.
- Risks: if `-f` is used, the second call intentionally truncates output space and ignores the second `puff()` return code; `load()` treats empty input and I/O failure the same (`len == 0`).
- Study notes: the two-pass pattern is the clearest consumer example for `puff()`’s API contract and error codes.

## `sources/binutils-gdb/zlib/contrib/testzlib/testzlib.c`
- Purpose: Windows-only ad hoc benchmark and correctness test for zlib `deflate`/`inflate` over a whole file using configurable chunk sizes and compression level.
- Important symbols: timing helpers `BeginCountPerfCounter`, `GetMsecSincePerfCounter`, and `BeginCountRdtsc`/`GetResRdtsc`; file loader `ReadFileMemory()`; `main()` runs compress then decompress passes and compares output with input.
- Dependencies/config: hard depends on `windows.h`; uses `QueryPerformanceCounter`, `GetTickCount`, and x86/x64 `rdtsc` paths with inline asm or intrinsic declarations; uses zlib `deflateInit`, `deflate`, `inflateInit`, `inflate`.
- Integration role: contrib-only performance smoke test, not portable library code.
- Risks: Windows-specific inline assembly/intrinsic handling is fragile across toolchains; no cleanup of allocated buffers before exit; uses `long` for file/buffer sizes, which limits large-file safety.
- Study notes: demonstrates streaming compression/decompression in repeated fixed-size chunks with `Z_SYNC_FLUSH` and final `Z_FINISH`, useful for understanding zlib state machine usage rather than production benchmarking rigor.

## `sources/binutils-gdb/zlib/contrib/untgz/Makefile`
- Purpose: simple build recipe for the `untgz` gzip+tar extraction utility against the local zlib static library.
- Important targets: `untgz` links `untgz.o` with `../../libz.a`; `untgz.o` compiles with `-I../..`; `../../libz.a` target bootstraps by running `./configure; make` in the zlib root.
- Dependencies/config: `CC=cc`, `CFLAGS=-g`; assumes in-tree zlib static build and shell access.
- Integration role: contrib utility build, separate from main zlib build system.
- Risks/study notes: invoking `configure; make` from a sub-Makefile is simplistic and non-parallel-safe; good for quick local builds but not robust packaging.

## `sources/binutils-gdb/zlib/contrib/untgz/untgz.c`
- Purpose: small utility to list or extract files from a `.tar.gz` archive by streaming gzip decompression through zlib and parsing TAR blocks manually.
- Important symbols: TAR constants/typeflags; `struct tar_header` and `union tar_buffer`; attribute-restoration list `struct attr_item`; helpers `TGZfname`, `getoct`, `setfiletime`, `makedir`, `ExprMatch`, `tar()`, and `main()`.
- Dependencies/config: uses `zlib.h` `gzFile` APIs; has `_WIN32` portability shims for `mkdir`, `access`, `chmod`, `strdup`, and file-time setting; Unix path uses `utime`/`chmod`.
- Integration role: demonstrates zlib `gzread` usage on archive streams and provides a lightweight extraction example bundled with zlib.
- Risks: pathname handling is permissive and does not sanitize absolute paths or `..` traversal; GNU long-name handling only accepts names fitting one 512-byte block; `ExprMatch()` is a custom minimal matcher, not full regex/glob semantics.
- Study notes: TAR parsing is block-oriented and stateful via `getheader`/`remaining`; attribute restoration is deferred to the end to avoid directory permission/timestamp interference during extraction.

## `sources/binutils-gdb/zlib/contrib/vstudio/vc10/zlibvc.def`
- Purpose: Windows module-definition file declaring exported zlib, minizip unzip, and minizip zip symbols with stable ordinals for the Visual Studio 2010 build.
- Important contents: exports core compression APIs (`deflate*`, `inflate*`, `crc32*`, `gz*`), minizip APIs (`unz*`, `zip*`), filefunc helpers, and later-added functions grouped by zlib version comments.
- Dependencies/config: `LIBRARY`, `VERSION 1.3.1`, and explicit ordinals; this is linker/ABI configuration, not C source.
- Integration role: fixes DLL export surface and ordinal compatibility for Windows consumers expecting `zlibwapi`/`zlib1`-style symbols.
- Risks/study notes: ordinal stability matters; any mismatch with compiled implementation or omission/addition without coordination is an ABI break. The minizip exports make these contrib APIs part of the Windows DLL contract here.

## `sources/binutils-gdb/zlib/contrib/vstudio/vc11/zlibvc.def`
- Purpose: same export-definition role as the vc10 file, but for the Visual Studio 2012-era project set.
- Important contents: identical visible export list and ordinals, including zlib core, `gz*`, `unz*`, `zip*`, Win32 filefunc helpers, and newer CRC combine helpers through ordinals 176–178.
- Dependencies/config: `VERSION 1.3.1`; consumed by the VS linker.
- Integration role: preserves a consistent DLL ABI across Visual Studio project generations.
- Risks/study notes: because the content is duplicated across VS versions, drift between `.def` copies is the main maintenance hazard.

## `sources/binutils-gdb/zlib/contrib/vstudio/vc12/zlibvc.def`
- Purpose: Visual Studio 2013 export-definition file for the zlib/minizip DLL.
- Important contents: same ordinalized export surface as sibling `.def` files, including both legacy 32-bit and Zip64 minizip entry points.
- Dependencies/config: pure linker metadata, `VERSION 1.3.1`.
- Integration role: ABI pinning for one project generation, likely paired with a vc12 solution/project not shown here.
- Risks/study notes: any change here must stay synchronized with other `vstudio/*/zlibvc.def` copies and actual object code.

## `sources/binutils-gdb/zlib/contrib/vstudio/vc14/zlibvc.def`
- Purpose: Visual Studio 2015 export-definition file for the Windows zlib DLL.
- Important contents: same stable export map and ordinals as vc10/vc11/vc12, including minizip support and post-1.2.12 CRC combine helpers.
- Dependencies/config: linker-facing `.def`, `VERSION 1.3.1`.
- Integration role: enables consistent DLL names/ordinals across compiler versions while keeping the same public symbol contract.
- Risks/study notes: the repeated manual lists are easy to desynchronize; ordinals are the compatibility-critical data, not just names.

## `sources/binutils-gdb/zlib/contrib/vstudio/vc17/zlibvc.def`
- Purpose: Visual Studio 2022-era export-definition file for zlib/minizip DLL packaging.
- Important contents: same export surface as earlier `.def` files, suggesting intentional ABI continuity across toolchain generations.
- Dependencies/config: linker input only; `VERSION 1.3.1`.
- Integration role: keeps modern VS builds binary-compatible with the established export contract.
- Risks/study notes: identical duplication is useful as a compatibility signal, but still a maintenance burden if future symbols are added.

## `sources/binutils-gdb/zlib/contrib/vstudio/vc9/zlibvc.def`
- Purpose: Visual Studio 2008 export-definition file for zlib/minizip DLL builds.
- Important contents: ordinalized export map spanning core zlib, gzip wrappers, minizip unzip/zip APIs, Win32 filefunc helpers, and newer CRC utilities.
- Dependencies/config: linker metadata with `VERSION 1.3.1`.
- Integration role: oldest VS variant in this set, showing long-lived ABI expectations carried forward into newer `.def` files.
- Risks/study notes: because even the vc9 file includes newer exports up through 1.2.12 comments, consumers may rely on one superset DLL interface regardless of VS project version.

## `sources/binutils-gdb/zlib/crc32.c`
- Purpose: optimized CRC-32 implementation for zlib, with support for byte-wise fallback, braided multiword CRC, optional dynamic table generation, optional ARM hardware CRC instructions, and CRC-combine operators.
- Important symbols: compile-time tuning macros `N` and `W`; polynomial `POLY`; helpers `multmodp()`, `x2nmodp()`, `make_crc_table()`, `braid()`, `crc_word()`/`crc_word_big()`; public APIs `get_crc_table()`, `crc32_z()`, `crc32()`, `crc32_combine*()`.
- Dependencies/config: uses `zutil.h`; `DYNAMIC_CRC_TABLE` toggles runtime table generation guarded by a custom `once()` abstraction; `MAKECRCH` turns the file into a generator for `crc32.h`; `ARMCRC32` selects AArch64 CRC intrinsics/inline asm path; `Z_TESTN`/`Z_TESTW` override tuning.
- Integration role: core library implementation backing exported CRC APIs and combine operations; `get_crc_table()` is also exposed for asm/users needing initialized tables.
- Risks: without C11 atomics, dynamic table initialization is explicitly not thread-safe; multiple architecture/codegen paths raise portability complexity; performance tuning via `N`/`W` depends on platform assumptions.
- Study notes: the braided algorithm processes `N` interleaved words and combines their CRCs algebraically; the file doubles as both runtime code and code generator, so `MAKECRCH` changes semantics significantly.
