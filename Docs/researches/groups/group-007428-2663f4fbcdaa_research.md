## `sources/mold/third-party/zlib/contrib/iostream2/zstream.h`
- Purpose: legacy C++ wrapper over zlib `gz*` APIs, exposing `izstream`/`ozstream` for binary object I/O plus a lightweight ASCII path through `ostrstream`.
- Important symbols: `zstringlen` encodes string length as either one byte or `255` plus a `size_t`; `read()`/`write()` templates serialize raw object bytes; `operator>` and `operator<` are overloaded for binary extraction/insertion; `operator<<` routes formatted output into an internal `ostrstream`.
- Dependencies/config: relies on old pre-standard headers (`<strstream.h>`), C stdio `FILE*`, and `zlib.h`; `_WIN32` path forces binary file mode via `setmode(fileno(fp), O_BINARY)`.
- Integration role: standalone contrib adapter for projects using zlib but not modern iostream abstractions; it directly wraps `gzopen`, `gzdopen`, `gzread`, `gzwrite`, `gzflush`, `gzclose`.
- Risks: raw object serialization is ABI-fragile across endianness, padding, and `size_t` width; `close()` calls `gzclose(m_fp)` even if `m_fp` is null; no read/write result validation; `ostrstream::str()` ownership is manual and old-library-dependent.
- Study notes: the string format here is custom, not gzip metadata; binary and ASCII paths are separate, with `os_flush()` bridging formatted text into compressed output.

## `sources/mold/third-party/zlib/contrib/iostream2/zstream_test.cpp`
- Purpose: smoke test and usage example for `zstream.h` binary string serialization and ASCII formatted output.
- Important symbols: writes three strings with `out < ...`, reads them back via `read_string()` and `operator>`, then reopens the gzip file and writes formatted text with manipulators like `setw`, `setfill`, `setprecision`.
- Dependencies/config: depends on legacy iostream2 headers (`iomanip.h`) and the contrib `zstream.h` API.
- Integration role: demo-only validation for the nonstandard operators and `read_string()` allocation behavior.
- Risks: `void main()` is non-standard; `char* g = "Goodbye";` is invalid in modern C++; no assertions, only console output; leaks/ownership are manual and only partially cleaned up.
- Study notes: demonstrates that `ozstream` supports both raw binary payloads and later text emission to the same `.gz` file, but by reopening it rather than mixing formats in one stream session.

## `sources/mold/third-party/zlib/contrib/iostream3/test.cc`
- Purpose: example/test driver for the newer `gzifstream`/`gzofstream` classes built on `gzfilebuf`.
- Important symbols: exercises buffered and “unbuffered” modes via `rdbuf()->pubsetbuf(0,0)`, and runtime compression selection via the `setcompression()` manipulator.
- Dependencies/config: includes `zfstream.h` and standard `<iostream>`; assumes zlib compression constants like `Z_NO_COMPRESSION`.
- Integration role: demonstrates the intended standard-iostream-style API for contrib/iostream3, including `getline`, stream insertion, and buffer inspection with `in_avail()`.
- Risks: it is a demo rather than a real test, so failures are observational; unbuffered mode still uses a minimal get buffer by design, which may surprise readers expecting fully unbuffered behavior.
- Study notes: useful for understanding how `gzfilebuf` maps standard stream operations onto gzip storage, especially compression manipulation and buffer policy changes.

## `sources/mold/third-party/zlib/contrib/iostream3/zfstream.cc`
- Purpose: implementation of a standard-compliant stream buffer and stream wrappers for gzip files.
- Important symbols: `gzfilebuf::open/attach/close`, `open_mode()` translating `std::ios_base::openmode` to zlib mode strings, `underflow()`/`overflow()` bridging streambuf reads and writes to `gzread`/`gzwrite`, and `setbuf()` toggling internal/external buffering.
- Dependencies/config: depends on `zfstream.h`, C string helpers, `BUFSIZ`, and zlib `gz*` functions including `gzsetparams`.
- Integration role: this is the core implementation behind `gzifstream` and `gzofstream`; it gives contrib users a closer analogue to `ifstream`/`ofstream` than the older iostream2 wrapper.
- Risks: no seeking/putback/read-write dual mode support; `overflow()` depends on careful pointer invariants and manual buffer management; close/sync error paths collapse to `NULL`/`failbit` without rich diagnostics.
- Study notes: “unbuffered” output is implemented by disabling the put area, but input still keeps a tiny buffer; `own_fd` and `own_buffer` separate file lifetime from buffer lifetime, which matters when attaching to existing descriptors.

## `sources/mold/third-party/zlib/contrib/iostream3/zfstream.h`
- Purpose: public interface for the iostream3 gzip stream classes and compression manipulator.
- Important symbols: `gzfilebuf`, `gzifstream`, `gzofstream`, and template `gzomanip2`; inline `setcompression(gzofstream&, int, int)` mutates the underlying `gzfilebuf`.
- Dependencies/config: includes `<istream>`, `<ostream>`, and `zlib.h`; relies on C++ streambuf virtual hooks like `showmanyc`, `underflow`, `overflow`, `setbuf`, `sync`.
- Integration role: exports the ABI and behavior surface for gzip-backed C++ streams; callers interact almost entirely through this header.
- Risks: interface documents missing features explicitly, so callers expecting filebuf parity may break on seeking or putback; the manipulator API is custom and only targets `gzofstream`.
- Study notes: the header is the best map of design intent: gzip streams should feel like standard streams, but only for sequential read or sequential write.

## `sources/mold/third-party/zlib/contrib/minizip/Makefile`
- Purpose: simple non-autotools build script for demo executables `miniunz` and `minizip`.
- Important symbols/config: `CFLAGS := $(CFLAGS) -O -I../..`; object lists link directly against `../../libz.a`; `test` target round-trips a sample file through zip/unzip and compares output.
- Dependencies/config: assumes a prebuilt static zlib archive in the parent tree and a POSIX-like shell environment.
- Integration role: lightweight developer build path for contrib/minizip outside the autotools/libtool flow.
- Risks: hardcodes `libz.a` location and simple `.c.o` rule; no shared library build, install, or dependency tracking; test only exercises the CLI samples.
- Study notes: useful to see the minimal required objects for unzip vs zip frontends.

## `sources/mold/third-party/zlib/contrib/minizip/Makefile.am`
- Purpose: Automake/libtool build definition for the Minizip library, optional demos, headers, and pkg-config metadata.
- Important symbols/config: `libminizip_la_SOURCES`, `libminizip_la_LDFLAGS = ... -version-info 1:0:0 -lz`, conditional `WIN32` inclusion of `iowin32.c/h`, and `COND_DEMOS` gating `miniunzip`/`minizip`.
- Dependencies/config: consumes zlib source/build dirs via `AM_CPPFLAGS` and `AM_LDFLAGS`; installs public headers under `$(includedir)/minizip`.
- Integration role: authoritative packaging/build description for creating `libminizip.la` and the installed development surface.
- Risks: library ABI versioning is fixed here; demo binary name is `miniunzip` while the plain Makefile uses `miniunz`, so packaging/build paths differ slightly.
- Study notes: this file shows the intended public API set: `crypt.h`, `ioapi.h`, `mztools.h`, `unzip.h`, `zip.h`, plus optional Windows I/O helpers.

## `sources/mold/third-party/zlib/contrib/minizip/configure.ac`
- Purpose: Autoconf entry point for generating the Minizip configure script.
- Important symbols/config: `AC_INIT([minizip], [1.3.1], ...)`, `LT_INIT`, `--enable-demos` option mapped to `COND_DEMOS`, `WIN32` host detection, and `AC_CHECK_HEADER([unistd.h], ...)`.
- Dependencies/config: autotools/libtool environment; outputs `Makefile` and `minizip.pc`.
- Integration role: controls platform conditionals and whether sample programs are built alongside the library.
- Risks: host detection is narrow and mostly tailored to MinGW; `HAVE_UNISTD_H` is force-substituted rather than generated through a config header in this snippet.
- Study notes: build-time feature surface is small; most portability is handled in source-level preprocessor logic rather than extensive configure tests.

## `sources/mold/third-party/zlib/contrib/minizip/crypt.h`
- Purpose: inline implementation of classic PKWARE “traditional” ZIP encryption/decryption support.
- Important symbols: `CRC32`, `decrypt_byte`, `update_keys`, `init_keys`, `zdecode`, `zencode`, and `crypthead` under `INCLUDECRYPTINGCODE_IFCRYPTALLOWED`.
- Dependencies/config: requires zlib CRC table types (`z_crc_t`) and callers to manage `pkeys`; uses `rand`, `srand`, `time` when header generation is enabled.
- Integration role: included into zip/unzip code paths to support password-protected archives using the legacy stream cipher.
- Risks: explicitly does not support AES/strong encryption; algorithm is weak by modern standards; header uses global static `calls` and `rand()` state; some arithmetic assumptions are noted as problematic on 16-bit systems.
- Study notes: this is a header-only implementation because minizip includes it conditionally into translation units that need encryption helpers.

## `sources/mold/third-party/zlib/contrib/minizip/ioapi.c`
- Purpose: default file-I/O adapter layer for Minizip, including 32-bit/64-bit bridging helpers and stdio-backed callback tables.
- Important symbols: `call_zopen64`, `call_zseek64`, `call_ztell64`, `fill_zlib_filefunc64_32_def_from_filefunc32`, `fill_fopen_filefunc`, `fill_fopen64_filefunc`.
- Dependencies/config: platform-dependent `FOPEN_FUNC`/`FTELLO_FUNC`/`FSEEKO_FUNC` macros select normal or 64-bit stdio entry points; uses callback types from `ioapi.h`.
- Integration role: decouples unzip/zip core logic from the underlying filesystem API, enabling alternate backends and Zip64-aware offsets.
- Risks: 64-to-32 fallback truncation returns `-1` when offset cannot fit; open modes are minimal (`rb`, `r+b`, `wb`); callback layer does not add extra validation beyond stdio return codes.
- Study notes: the 64/32 bridge structure is central to Minizip portability: core code consumes one abstract interface even when callers only provide legacy 32-bit callbacks.

## `sources/mold/third-party/zlib/contrib/minizip/ioapi.h`
- Purpose: public callback ABI for Minizip file access, with Zip64 type definitions and helper macros.
- Important symbols: `ZPOS64_T`, `zlib_filefunc_def`, `zlib_filefunc64_def`, `zlib_filefunc64_32_def`, and dispatch macros `ZOPEN64`, `ZTELL64`, `ZSEEK64`, `ZREAD64`, `ZWRITE64`.
- Dependencies/config: sets large-file feature macros on non-Windows/non-Apple builds; conditionally maps `fopen64`/`ftello64`/`fseeko64` for BSD/MSVC and custom configurations.
- Integration role: this is the abstraction boundary consumed by `zip.c`/`unzip.c`; custom storage layers plug in here.
- Risks: type and macro selection is heavily preprocessor-driven, so build environments can subtly affect ABI and large-file behavior; `ZPOS64_T` width depends on config/header availability.
- Study notes: understanding this header is prerequisite to following Minizip’s Zip64 support and Windows-specific I/O replacement paths.

## `sources/mold/third-party/zlib/contrib/minizip/iowin32.c`
- Purpose: Windows-specific implementation of the Minizip file callback ABI using Win32 handles instead of stdio.
- Important symbols: `WIN32FILE_IOWIN`, `win32_translate_open_mode`, `win32_open*_file_func`, `win32_read_file_func`, `win32_write_file_func`, `win32_tell64_file_func`, `win32_seek64_file_func`, and `fill_win32_filefunc*`.
- Dependencies/config: depends on `<windows.h>`, `CreateFile`/`CreateFile2`, `ReadFile`, `WriteFile`, `SetFilePointerEx`, and Minizip callback structs.
- Integration role: provides correct 64-bit file positioning and Unicode/ANSI variants for Windows callers, especially for large archives and non-stdio environments.
- Risks: manual heap allocation for `WIN32FILE_IOWIN`; some functions declare unused `mode_fopen`; behavior differs between WinRT-style and classic Win32 APIs; error reporting is numeric `GetLastError()` state only.
- Study notes: the `A` and `W` variants matter because `unzOpen64`/`zipOpen64` accept opaque path pointers when a custom open callback is in use.

## `sources/mold/third-party/zlib/contrib/minizip/iowin32.h`
- Purpose: declarations for the Win32 callback table fillers.
- Important symbols: `fill_win32_filefunc`, `fill_win32_filefunc64`, `fill_win32_filefunc64A`, `fill_win32_filefunc64W`.
- Dependencies/config: requires `<windows.h>` and Minizip callback types from previously included headers.
- Integration role: small public bridge so sample tools or embedding code can switch Minizip from stdio-backed callbacks to native Win32 callbacks.
- Risks: header itself does not include `ioapi.h`, so include order matters; Windows-only.
- Study notes: the narrow API surface reflects that all real logic lives in `iowin32.c`.

## `sources/mold/third-party/zlib/contrib/minizip/miniunz.c`
- Purpose: command-line unzip/list demo built on `unzip.h`.
- Important symbols: `do_list`, `do_extract_currentfile`, `do_extract`, `do_extract_onefile`, `makedir`, `change_file_date`, and command-line options `-e/-x/-v/-l/-o/-p/-d`.
- Dependencies/config: uses `unz*` APIs, platform-specific directory/time handling, optional Win32 I/O callbacks via `fill_win32_filefunc64A`, and large-file stdio macros.
- Integration role: sample consumer of the unzip library showing listing, extraction, password support, and Zip64-aware opening.
- Risks: filename sanitization is weak and ad hoc; the code strips leading `/` and `.` but still rewrites paths based on embedded `..` patterns imperfectly; interactive overwrite prompts use `scanf`; many operations print and continue rather than structuring recoverable errors.
- Study notes: good reference for the public unzip API sequence: open archive, query file info, open current file, stream contents out, close current file, advance.

## `sources/mold/third-party/zlib/contrib/minizip/minizip.c`
- Purpose: command-line zip creation/appending demo built on `zip.h`.
- Important symbols: `filetime`, `check_exist_file`, `getFileCrc`, `isLargeFile`, option parsing for `-o/-a/-0..-9/-p/-j`, and the core `zipOpenNewFileInZip3_64` write loop.
- Dependencies/config: uses `zip.h`, zlib `crc32_z`, large-file stdio macros, and optional Win32 callback setup through `fill_win32_filefunc64A`.
- Integration role: sample producer for Minizip archives, including Zip64 detection and optional legacy password encryption.
- Risks: password mode depends on weak traditional ZIP crypto; prompts are interactive and block automation unless flags are passed; Zip64 decision is based on source file size only; path stripping only removes leading separators or optionally keeps basename.
- Study notes: demonstrates required pre-CRC step for encrypted files and the raw file streaming model expected by the zip API.

## `sources/mold/third-party/zlib/contrib/minizip/minizip.pc.in`
- Purpose: pkg-config template for installed Minizip consumers.
- Important symbols/config: exposes `Libs: -L${libdir} -lminizip`, `Libs.private: -lz`, and `Cflags: -I${includedir}` with headers installed under `includedir/minizip`.
- Dependencies/config: filled by `configure` with package version and installation prefixes.
- Integration role: packaging metadata for downstream builds to discover the library and its zlib dependency.
- Risks: `Requires:` is empty, so static/private linkage assumptions live in `Libs.private`; consumers relying on transitive zlib linkage behavior may vary by toolchain.
- Study notes: confirms that Minizip is packaged as a separate library layered on top of zlib, not folded into the main zlib pkg-config surface.

## `sources/mold/third-party/zlib/contrib/minizip/mztools.c`
- Purpose: extra utility implementation centered on `unzRepair`, which reconstructs a missing central directory from sequential local file headers.
- Important symbols: `READ_*`/`WRITE_*` endian macros and `unzRepair(const char* file, const char* fileOut, const char* fileOutTmp, ...)`.
- Dependencies/config: uses raw stdio plus `zlib.h`/`unzip.h`; does not depend on the higher-level `unz*` traversal API for repair.
- Integration role: auxiliary recovery tool/library function for damaged ZIP files where file entries are still present but the central directory is gone.
- Risks: recovery logic only understands classic local headers and writes classic EOCD records; large entries are fully loaded into memory with `malloc(dataSize)`; Zip64 metadata and comments are not reconstructed here.
- Study notes: it is essentially a structural copier that rebuilds central-directory records from local-header metadata, not a validator or decompressor.

## `sources/mold/third-party/zlib/contrib/minizip/mztools.h`
- Purpose: public declaration for the recovery helper in `mztools.c`.
- Important symbols: `unzRepair` prototype and C linkage guards.
- Dependencies/config: includes `zlib.h` and `unzip.h`.
- Integration role: small optional extension header layered on top of the unzip API surface.
- Risks: no separate feature macros or versioning guards beyond standard includes.
- Study notes: public API is intentionally tiny; all semantics are encoded in the `unzRepair` comment.

## `sources/mold/third-party/zlib/contrib/minizip/unzip.c`
- Purpose: core Minizip unzip implementation, including central-directory parsing, file iteration, Zip64 handling, decompression, optional bzip2 support, and legacy decryption.
- Important symbols: internal states `unz64_s` and `file_in_zip64_read_info_s`; directory search helpers `unz64local_SearchCentralDir`/`SearchCentralDir64`; metadata readers `unz64local_getShort/getLong/getLong64`; public API surface such as `unzOpen*`, `unzGetCurrentFileInfo*`, `unzGoTo*`, `unzOpenCurrentFile3`, `unzReadCurrentFile`, `unzCloseCurrentFile`.
- Dependencies/config: relies on `ioapi.h` callback ABI, zlib inflate, optional `bzlib.h` when `HAVE_BZIP2`, and `crypt.h` unless `NOUNCRYPT` disables decryption logic.
- Integration role: this is the main library implementation behind `unzip.h`; all archive traversal and entry extraction flow through this file.
- Risks: heavy manual parsing and state management; many legacy compatibility hacks around 32-bit vs 64-bit sizes; decryption is traditional ZIP only; `unzReadCurrentFile` mixes compressed/raw/decompressed paths and is easy to break if modified carelessly.
- Study notes: the core model is “current file” stateful iteration over central-directory entries, followed by a separate per-entry read state that tracks compression, CRC, offsets, and local extra-field access.

## `sources/mold/third-party/zlib/contrib/minizip/unzip.h`
- Purpose: public unzip API for opening archives, iterating entries, reading entry data, and accessing Zip64 metadata.
- Important symbols: opaque `unzFile`, status codes like `UNZ_OK`/`UNZ_BADZIPFILE`/`UNZ_CRCERROR`, metadata structs `unz_global_info64`, `unz_file_info64`, navigation structs `unz_file_pos`/`unz64_file_pos`, and all `unz*` function declarations.
- Dependencies/config: includes `zlib.h`, `ioapi.h`, and optionally `bzlib.h`; defines `Z_BZIP2ED` to expose bzip2-compressed-entry handling.
- Integration role: consumer-facing contract for the unzip side of Minizip, abstracting the callback layer and internal parser state.
- Risks: API is stateful and sequential; many 32-bit compatibility variants truncate 64-bit data; callers must pair `unzOpenCurrentFile*` and `unzCloseCurrentFile` correctly to avoid leaks or invalid state.
- Study notes: this header cleanly separates archive browsing from entry streaming, and exposes both classic and Zip64 forms for most metadata/navigation operations.
