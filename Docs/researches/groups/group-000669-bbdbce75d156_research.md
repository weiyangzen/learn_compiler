## `sources/binutils-gdb/zlib/contrib/iostream2/zstream.h`
Purpose: legacy pre-standard C++ wrapper over zlib `gz*` APIs, offering binary read/write helpers plus limited text streaming via `ostrstream`.

Important symbols/configuration:
- `izstream` wraps `gzopen`/`gzdopen`, `gzread`, `gzerror`, `gzclose`.
- `ozstream` wraps `gzopen`/`gzdopen`, `gzwrite`, `gzflush`, `gzerror`, `gzclose`.
- `zstringlen` encodes string lengths as 1 byte unless length >= 255, then writes a `Val` struct with marker `255`.
- Template helpers `read()`, `write()`, operators `>` and `<` implement raw object serialization.
- `SET_BINARY_MODE` is a Windows-only portability macro using `setmode(fileno(fp), O_BINARY)`.

Dependencies:
- `<strstream.h>`, `<string.h>`, `<stdio.h>`, `zlib.h`.
- Uses raw `FILE*`, `fileno()`, and zlib `gzFile`.

Integration role:
- Demonstrates one contrib-era C++ binding style for zlib, separate from the newer `iostream3` implementation.
- Intended for applications serializing POD-like objects and length-prefixed strings into `.gz` streams.

Risks:
- `close()` calls `gzclose(m_fp)` even when `m_fp` may be null.
- `operator>(izstream&, char*)` assumes caller provided enough space for the encoded string.
- `zstringlen` writes/reads `struct Val`, which is ABI-sensitive due to padding and `size_t` width.
- Raw template serialization is not portable across endianness, alignment, compiler ABI, or non-trivial C++ types.
- `ozstream::close()` deletes `m_os->str()` assuming `ostrstream` heap ownership semantics.

Study notes:
- This is intentionally old-style C++ I/O glue; compare with `iostream3/zfstream.*` for a more standard `streambuf`-based design.
- The ASCII `<<` path is buffered through an internal `ostrstream`, then flushed into gzip output.

## `sources/binutils-gdb/zlib/contrib/iostream2/zstream_test.cpp`
Purpose: minimal usage test for `zstream.h`, covering binary string serialization and formatted text output.

Important symbols/configuration:
- Writes `"This works well"`, stack buffer `h`, and string literal `g` using `ozstream::operator<`.
- Reads back via `read_string()` and `operator>` into heap/stack buffers.
- Reopens the same gzip file and writes formatted text with `setw`, `setfill`, `setprecision`.

Dependencies:
- `zstream.h`, `<math.h>`, `<stdlib.h>`, `<iomanip.h>`, and implicit `cout`/`endl` support from old iostream headers.

Integration role:
- Serves as an example and smoke test for the contrib iostream2 wrapper.

Risks:
- Uses `void main()`, which is non-standard.
- `char* g = "Goodbye";` is invalid in modern C++ because string literals are `const`.
- No assertions; correctness is manual via stdout or inspecting `temp.gz`.
- Depends on obsolete headers/APIs (`iomanip.h`, legacy iostream model).

Study notes:
- Confirms both binary length-prefixed string I/O and text-stream formatting paths exist in `ozstream`.
- Useful mainly as compatibility archaeology, not as a modern test.

## `sources/binutils-gdb/zlib/contrib/iostream3/test.cc`
Purpose: test/demo for the newer `gzifstream`/`gzofstream` stream classes.

Important symbols/configuration:
- Exercises buffered and “unbuffered” operation using `rdbuf()->pubsetbuf(0,0)`.
- Uses manipulator `setcompression(Z_NO_COMPRESSION)` to switch output compression mode.
- Reads lines with `getline()` and inspects `rdbuf()->in_avail()`.

Dependencies:
- `zfstream.h`, `<iostream>`.

Integration role:
- Demonstrates the intended public API of `iostream3`, especially standard-stream compatibility and runtime compression control.

Risks:
- Manual inspection test only; no automated verification.
- “Unbuffered” semantics rely on `gzfilebuf::setbuf()` behavior, which is custom and only partially matches standard expectations.

Study notes:
- This file is the best short reference for how `zfstream.h` is expected to be used.
- Shows that compression parameters are configured via stream insertion, not constructor args.

## `sources/binutils-gdb/zlib/contrib/iostream3/zfstream.cc`
Purpose: implementation of a standard-ish C++ `streambuf` over zlib `gzFile`, plus `gzifstream`/`gzofstream` wrappers.

Important symbols/configuration:
- `gzfilebuf` owns `gzFile`, open mode, and optional internal/external buffer.
- `open()`/`attach()` reject simultaneous `in|out` access.
- `open_mode()` maps `std::ios_base::openmode` to zlib mode strings (`r`, `w`, `a`, optional `b`).
- `underflow()` fills the get area via `gzread`.
- `overflow()` flushes the put area via `gzwrite`; with no put area it writes one byte directly.
- `setbuf()` supports external buffers or “unbuffered” mode via a minimal get buffer and null put buffer.
- `sync()` delegates to `overflow(EOF)`.

Dependencies:
- `zfstream.h`, `<cstring>`, `<cstdio>`, zlib `gzopen`/`gzdopen`/`gzread`/`gzwrite`/`gzclose`/`gzsetparams`.

Integration role:
- Core implementation behind the `iostream3` contrib API.
- Bridges zlib compressed files into standard C++ stream extraction/insertion workflows.

Risks:
- No seek support, no read/write mixed mode, no putback override; functionality is intentionally incomplete.
- `setcompression()` blindly calls `gzsetparams(file, ...)`; caller must ensure file is open and writable.
- External buffer handling resets both get and put pointers to the same memory; caller lifetime must outlive usage.
- Error signaling is mostly EOF/failbit driven; zlib-specific diagnostics are not surfaced through standard stream exceptions.

Study notes:
- `enable_buffer()` reserves one byte less than the full buffer for the put area so `overflow(c)` can append one extra char safely.
- “Unbuffered” output is implemented by disabling the put area only; reads still require at least a 1-byte buffer.

## `sources/binutils-gdb/zlib/contrib/iostream3/zfstream.h`
Purpose: public interface for the `iostream3` gzipped stream classes and the `setcompression` manipulator.

Important symbols/configuration:
- `gzfilebuf : std::streambuf` with overrides for `showmanyc`, `underflow`, `overflow`, `setbuf`, `sync`.
- `gzifstream` and `gzofstream` are thin wrappers around an embedded `gzfilebuf`.
- `gzomanip2<T1,T2>` implements a two-argument manipulator object.
- Inline overloads `setcompression(gzofstream&, int, int)` and `setcompression(int, int)` expose compression control.

Dependencies:
- `<istream>`, `<ostream>`, `zlib.h`.

Integration role:
- Defines the user-facing API for standard-compliant gzip streams in this contrib area.

Risks:
- Comments explicitly note unsupported seeking, putback, and simultaneous read/write.
- `rdbuf()` exposes mutable internal buffer state; callers can alter buffering and compression mid-stream.
- API depends on zlib’s `gzsetparams()` semantics, so compression changes are write-stream specific.

Study notes:
- The manipulator design mirrors standard iostream idioms and is the main ergonomic improvement over `iostream2`.
- Header comments document behavioral differences from standard `ifstream`/`ofstream`, notably `open()` calling `clear()` on success.

## `sources/binutils-gdb/zlib/contrib/masmx64/bld_ml64.bat`
Purpose: Windows batch build script for the x64 MASM contrib objects.

Important symbols/configuration:
- Builds `inffasx64.asm` and `gvmat64.asm` with `ml64.exe`.
- Uses `/Fl` listing output, `/c` compile-only, `/Zi` debug info.

Dependencies:
- Microsoft Macro Assembler for x64 (`ml64.exe`).

Integration role:
- Manual build helper for the AMD64 assembly fast paths.

Risks:
- Hard-coded filenames and toolchain assumptions; no include paths, output directories, or configuration detection.
- No linkage step, so consumers must know how to integrate resulting `.obj` files.

Study notes:
- This script maps directly to the two x64 asm sources: inflate fast path and deflate longest-match fast path.

## `sources/binutils-gdb/zlib/contrib/masmx64/gvmat64.asm`
Purpose: AMD64 MASM implementation of `longest_match`, the hot deflate match-finding routine.

Important symbols/configuration:
- Exports `longest_match` and `match_init`.
- Uses hard-coded `deflate_state` field offsets such as `dsWMask`, `dsWindow`, `dsPrev`, `dsLookahead`.
- `zlib1222add` defaults to `8`, with comments describing offset adjustments for older zlib layouts.
- Optional `INFOZIP` build path swaps in alternate globals/offset logic.
- Uses register-heavy loop with `prefetcht1`, 8-byte comparisons, and chain-length packing in `chainlenwmask`.

Dependencies:
- Tight ABI dependency on zlib/InfoZip `deflate_state` layout and Windows x64 calling convention.
- Built by `ml64.exe`.

Integration role:
- Replaces C `longest_match` for performance-sensitive deflate builds on 64-bit Windows/MASM environments.

Risks:
- Struct-offset coupling is brittle; any `deflate_state` layout drift can silently corrupt behavior.
- Comments explicitly warn that wrong offsets can “crash horribly”.
- Architecture-, assembler-, and compiler-specific; not portable.
- `INFOZIP` and zlib modes share one file, increasing maintenance complexity.

Study notes:
- The algorithm aggressively filters candidates using first/last word checks before full compare.
- `match_init` is a no-op placeholder for interface compatibility.

## `sources/binutils-gdb/zlib/contrib/masmx64/inffas8664.c`
Purpose: C wrapper that prepares state for the AMD64 assembly `inflate_fast` decoder and writes results back into `z_stream`/`inflate_state`.

Important symbols/configuration:
- Defines `type_ar` / `struct inffast_ar`, the exact memory layout consumed by `inffas8664fnc`.
- `inflate_fast(strm, start)` exists only under `#ifdef ASMINF`.
- `PAD_AVAIL_IN`/`PAD_AVAIL_OUT` are 6/258 on amd64 or MSVC AMD64, else 5/257.
- Aligns `ar.in` on a half-`hold` boundary before calling assembly.
- Interprets `ar.status`: `1` => `TYPE`, `2/3/4` => `BAD` with specific `strm->msg`.

Dependencies:
- `zutil.h`, `inftrees.h`, `inflate.h`, `inffast.h`, and external asm function `inffas8664fnc`.

Integration role:
- ABI bridge between normal zlib inflate state and the x64 assembly inner loop.

Risks:
- `type_ar` field order and offsets must exactly match the assembly source.
- Manual availability padding and bit/hold reconstruction are easy to break during upstream refactors.
- Only compiled when `ASMINF` is enabled; this is a specialized replacement path.

Study notes:
- This file is the best place to understand the assembly contract without reading raw asm first.
- The wrapper deliberately preserves zlib’s documented `inflate_fast()` preconditions.

## `sources/binutils-gdb/zlib/contrib/masmx64/inffasx64.asm`
Purpose: AMD64 MASM implementation of the `inflate_fast` inner decode loop.

Important symbols/configuration:
- Exports `inffas8664fnc`.
- Treats `rcx` as pointer to `struct inffast_ar`, then repurposes `rsp` to point at that struct.
- Implements literal/length decode, distance decode, direct output copies, window wraparound copies, and status returns.
- Writes final `in`, `out`, `bits`, `hold`, and `status` back into the passed struct.

Dependencies:
- Windows x64 ABI, `struct inffast_ar` memory layout from `inffas8664.c`, MASM syntax, zlib Huffman table encoding format.

Integration role:
- Hot-path decompressor used by the wrapper in `inffas8664.c`.

Risks:
- Stack/register save logic is hand-written and nontrivial; easy to invalidate with ABI changes.
- Hard dependency on zlib’s code-table format and wrapper struct offsets.
- Error states are encoded numerically, so caller and callee must stay synchronized.

Study notes:
- There are specialized branches for `dist == 1`, window clipping, and end-of-block handling.
- The file is intentionally low-level; the C wrapper is the right first stop for understanding semantics.

## `sources/binutils-gdb/zlib/contrib/masmx86/bld_ml32.bat`
Purpose: Windows batch build script for 32-bit MASM contrib objects.

Important symbols/configuration:
- Builds `match686.asm` and `inffas32.asm`.
- Uses `/coff`, `/Zi`, `/c`, and listing outputs `/Fl...lst`.

Dependencies:
- 32-bit MASM `ml.exe`.

Integration role:
- Manual helper to build the x86 deflate/inflate assembly accelerators.

Risks:
- Toolchain- and path-specific; no environment validation.
- No conditional flags for zlib version/feature macros even though the asm sources depend on them.

Study notes:
- Mirrors the x64 script but targets the older x86-specific fast paths.

## `sources/binutils-gdb/zlib/contrib/masmx86/inffas32.asm`
Purpose: 32-bit MASM implementation of `inflate_fast`, with optional MMX path selection.

Important symbols/configuration:
- Exports `_inflate_fast`.
- `inflate_fast_use_mmx` controls runtime MMX selection: `1` undecided, `2` use MMX, `3` no MMX.
- Hard-coded `inflate_state` offsets such as `mode_state`, `wsize_state`, `hold_state`, `lencode_state`.
- `zlib1222sup equ 8` adjusts offsets for newer zlib versions.
- Provides static error strings for invalid literal/length code, invalid distance code, and invalid distance too far back.
- Contains both scalar and MMX decode/copy loops.

Dependencies:
- 32-bit x86 calling conventions, MASM, zlib `inflate_state` and Huffman table layout.

Integration role:
- Specialized inflate fast path for 32-bit Windows/x86 builds using MASM.

Risks:
- Extremely layout-sensitive to zlib internals.
- Runtime CPUID/MMX detection adds architecture complexity and old-CPU-specific code paths.
- The build-time `NO_GUNZIP`/`GUNZIP` mode constants alter `inflate_state->mode` numeric values; mismatches would be catastrophic.

Study notes:
- This file mixes algorithmic logic with CPU feature dispatch; understanding the scalar path first is easier.
- The comments indicate it was translated from `inffas86.c` / `inffast.S`, not maintained as a primary source.

## `sources/binutils-gdb/zlib/contrib/masmx86/match686.asm`
Purpose: 32-bit MASM implementation of deflate `longest_match`, optimized for Pentium Pro–class and newer x86 CPUs.

Important symbols/configuration:
- Exports `_longest_match`/`_match_init` or undecorated names under `NOUNDERLINE`.
- `zlib1222add equ 8` controls `deflate_state` offset assumptions.
- Uses locals like `chainlenwmask`, `windowbestlen`, `scanstart`, `scanend`, `nicematch`, `bestlen`.
- Hard-coded `deflate_state` offsets `dsWSize`, `dsWindow`, `dsPrev`, `dsLookahead`, etc.

Dependencies:
- 32-bit x86 ABI, MASM, zlib internal `deflate_state` layout.

Integration role:
- Deflate-side accelerator analogous to `gvmat64.asm`, but for x86.

Risks:
- Same ABI fragility as other contrib assembly files.
- Multiple naming/compatibility modes increase integration surface.
- Comments say this code assumes specific structure packing; wrong packing or upstream layout changes will break it.

Study notes:
- Core algorithm is the same high-level candidate-chain scan seen in the x64 version.
- `match_init` is again a no-op compatibility stub.

## `sources/binutils-gdb/zlib/contrib/minizip/Makefile`
Purpose: simple standalone makefile for building demo programs `miniunz` and `minizip` against the parent zlib static library.

Important symbols/configuration:
- `CFLAGS := $(CFLAGS) -O -I../..`
- `UNZ_OBJS = miniunz.o unzip.o ioapi.o ../../libz.a`
- `ZIP_OBJS = minizip.o zip.o ioapi.o ../../libz.a`
- `test` target creates a sample archive, lists it, extracts it, and compares output.

Dependencies:
- C compiler, parent `../../libz.a`, local `zip.c`/`unzip.c`/`ioapi.c`.

Integration role:
- Non-Autotools build path for demo executables only.

Risks:
- Does not build `mztools.c`, Windows-specific `iowin32.c`, or a reusable library.
- Hard-coded static library path and Unix shell utilities in `test`/`clean`.
- No link flags beyond zlib archive inclusion; platform portability is limited.

Study notes:
- Good minimal map of which sources are needed for CLI demos versus library packaging.

## `sources/binutils-gdb/zlib/contrib/minizip/Makefile.am`
Purpose: Automake recipe for packaging `libminizip`, headers, pkg-config metadata, and optional demo binaries.

Important symbols/configuration:
- `lib_LTLIBRARIES = libminizip.la`
- `COND_DEMOS` gates `miniunzip` and `minizip`.
- `WIN32` conditional adds `iowin32.c`/`iowin32.h`.
- `libminizip_la_SOURCES` includes `ioapi.c`, `mztools.c`, `unzip.c`, `zip.c`, and optional Win32 IO.
- `libminizip_la_LDFLAGS = ... -version-info 1:0:0 -lz`

Dependencies:
- Autotools/Libtool environment and top-level zlib source/build directories.

Integration role:
- Canonical packaged build definition for the minizip library subset.

Risks:
- Demo program name is `miniunzip` here, while the standalone makefile target is `miniunz`; downstream packagers need to notice the mismatch.
- Assumes external zlib build tree layout via `../..`.

Study notes:
- This file shows the intended install surface: library, public headers, and `minizip.pc`.

## `sources/binutils-gdb/zlib/contrib/minizip/configure.ac`
Purpose: Autoconf input for configuring minizip library/demo builds.

Important symbols/configuration:
- `AC_INIT([minizip], [1.3.1], [bugzilla.redhat.com])`
- `LT_INIT`, `AM_INIT_AUTOMAKE([foreign])`
- `--enable-demos` toggles `COND_DEMOS`.
- Host case match sets `WIN32=yes` for MinGW targets.
- `AC_CHECK_HEADER([unistd.h], [HAVE_UNISTD_H=1], [])`
- Generates `Makefile` and `minizip.pc`.

Dependencies:
- Autoconf, Automake, Libtool.

Integration role:
- Feature/config detection layer for the Automake build.

Risks:
- Versioning here is packaging metadata only; it may drift independently from source comments.
- Win32 detection is host-triplet based and narrow.
- `HAVE_UNISTD_H` is exported manually, suggesting portability glue may be fragile.

Study notes:
- The only user-facing configure feature visible here is demo binary enablement; core library feature selection is mostly compile-time macro driven in source.

## `sources/binutils-gdb/zlib/contrib/minizip/crypt.h`
Purpose: inline implementation of classic PKWARE “traditional” ZIP encryption/decryption helpers used by minizip/unzip.

Important symbols/configuration:
- `CRC32(c, b)` macro updates keys through the zlib CRC table.
- `decrypt_byte()`, `update_keys()`, `init_keys()`.
- `zdecode` and `zencode` macros.
- Optional `crypthead()` under `INCLUDECRYPTINGCODE_IFCRYPTALLOWED` creates the 12-byte encrypted header.

Dependencies:
- `z_crc_t`, `Byte`, and CRC table from zlib.
- `rand()`, `srand()`, `time()` for header generation when enabled.

Integration role:
- Shared low-level crypto primitive for password-protected ZIP read/write paths.

Risks:
- Explicitly only supports legacy PKWARE encryption, not AES/strong encryption.
- Uses old weak ZIP crypto.
- `crypthead()` randomness comes from `rand()` seeded with `time() ^ ZCR_SEED2`, which is not strong.
- Static inline helpers in a header duplicate code into each translation unit.

Study notes:
- `unzip.c` defines `NOUNCRYPT`, so only decryption paths are relevant there; write-side header generation is gated separately.
- The code is historically oriented toward compatibility, not modern security.

## `sources/binutils-gdb/zlib/contrib/minizip/ioapi.c`
Purpose: portable FILE-based implementation of the minizip file-function abstraction, including 32/64-bit adapter glue.

Important symbols/configuration:
- Platform macros choose `fopen`/`ftello`/`fseeko` vs `fopen64`/`ftello64`/`fseeko64`.
- `call_zopen64`, `call_zseek64`, `call_ztell64` adapt mixed 32/64 callback sets.
- `fill_zlib_filefunc64_32_def_from_filefunc32()` populates a hybrid callback table.
- `fill_fopen_filefunc()` and `fill_fopen64_filefunc()` install stdio-backed callbacks.

Dependencies:
- `ioapi.h`, stdio FILE APIs, zlib callback typedefs.

Integration role:
- Default IO backend for `zip.c`/`unzip.c`; abstracts filesystem operations from archive logic.

Risks:
- 64-bit fallback truncates offsets when only 32-bit callbacks are available.
- Mode translation is minimal (`rb`, `r+b`, `wb`) and does not support append semantics here.
- Relies on libc large-file APIs being correctly mapped by macros.

Study notes:
- The `zlib_filefunc64_32_def` adapter is central: archive code can operate uniformly while callers provide either 32-bit or 64-bit hooks.
- For Windows native handles, this layer is replaced by `iowin32.c`.

## `sources/binutils-gdb/zlib/contrib/minizip/ioapi.h`
Purpose: public header defining the minizip pluggable file I/O callback ABI and large-file portability types/macros.

Important symbols/configuration:
- Large-file feature macros for non-Windows/non-Apple builds.
- `ZPOS64_T` typedef selection via custom type, `stdint.h`, MSVC `unsigned __int64`, or `unsigned long long`.
- Callback typedefs: `open_file_func`, `read_file_func`, `write_file_func`, `tell/seek` 32-bit and 64-bit variants.
- Structures: `zlib_filefunc_def`, `zlib_filefunc64_def`, `zlib_filefunc64_32_def`.
- Macros `ZOPEN64`, `ZTELL64`, `ZSEEK64`, `ZREAD64`, `ZWRITE64`, `ZCLOSE64`, `ZERROR64`.

Dependencies:
- `<stdio.h>`, `<stdlib.h>`, `zlib.h`.

Integration role:
- Core ABI boundary between minizip archive logic and the underlying storage backend.

Risks:
- Large-file feature macro definitions are invasive and may interact poorly with build-system-defined flags.
- 32/64-bit dual API is flexible but easy to misuse; callers must provide consistent callback sets.
- `#define _FILE_OFFSET_BIT 64` looks suspicious; common convention is `_FILE_OFFSET_BITS`.

Study notes:
- Understanding this header is necessary before reading `ioapi.c`, `iowin32.c`, `zip.c`, or `unzip.c`.
- The mixed 64/32 structure is an internal compatibility bridge, not just a public convenience.

## `sources/binutils-gdb/zlib/contrib/minizip/iowin32.c`
Purpose: Windows-specific file-function backend using Win32 handles instead of stdio, including 64-bit seek/tell support and ANSI/Unicode entry points.

Important symbols/configuration:
- `WIN32FILE_IOWIN` stores `HANDLE hf` and last error.
- `win32_translate_open_mode()` maps minizip open flags to Win32 access/disposition/share flags.
- `win32_open64_file_func`, `win32_open64_file_funcA`, `win32_open64_file_funcW`, and `win32_open_file_func`.
- `MySetFilePointerEx()` abstracts 64-bit seeking for APIs/toolchains without direct `SetFilePointerEx`.
- `fill_win32_filefunc*()` populates callback tables.

Dependencies:
- `windows.h`, Win32 file APIs, `ioapi.h`, `zlib.h`.

Integration role:
- Native Windows IO backend used by the demo tools and available to library consumers needing wide-path or handle-based access.

Risks:
- Several locals like `mode_fopen` are unused noise.
- Error handling stores only last Win32 error code; no richer translation.
- Unicode/ANSI behavior depends on which fill function the caller chooses.
- Uses heap allocation per opened stream wrapper.

Study notes:
- The WinRT detection path switches to `CreateFile2`; otherwise classic Win32 APIs are used.
- `fill_win32_filefunc64A()` is what the CLI demos use for explicit ANSI filename handling.

## `sources/binutils-gdb/zlib/contrib/minizip/iowin32.h`
Purpose: Win32 backend header exporting helper functions that populate `ioapi` callback tables.

Important symbols/configuration:
- Declares `fill_win32_filefunc`, `fill_win32_filefunc64`, `fill_win32_filefunc64A`, `fill_win32_filefunc64W`.

Dependencies:
- `windows.h`, `ioapi.h` types via inclusion order in consumers.

Integration role:
- Thin declaration layer for consumers that want the Windows-native minizip backend.

Risks:
- Header assumes Windows build environment; no guarding around inclusion beyond relying on caller platform logic.
- Does not include `ioapi.h` directly, so declaration validity depends on include order in some consumers.

Study notes:
- The A/W split is meaningful: the demos choose `A` explicitly rather than `TCHAR`-dependent dispatch.

## `sources/binutils-gdb/zlib/contrib/minizip/miniunz.c`
Purpose: command-line unzip demo utility built on `unzip.c`.

Important symbols/configuration:
- CLI flags: `-e`, `-x`, `-v`, `-l`, `-o`, `-p password`, `-d extractdir`.
- Large-file `FOPEN_FUNC`/`FTELLO_FUNC`/`FSEEKO_FUNC` portability macros duplicated locally.
- Uses `USEWIN32IOAPI` on Windows and opens archives with `unzOpen2_64()` plus `fill_win32_filefunc64A()`.
- Core helpers: `change_file_date`, `mymkdir`, `makedir`, `do_list`, `do_extract_currentfile`, `do_extract`, `do_extract_onefile`.

Dependencies:
- `unzip.h`, stdio/libc, optional Win32 IO backend, filesystem APIs, zlib unzip API.

Integration role:
- Demo client and informal reference implementation for archive listing and extraction.

Risks:
- Path sanitization is weak: it strips leading `.` and `/` and heuristically looks for `".."`, but still trusts embedded relative components and unusual path forms.
- Prompts use `scanf("%1s", ...)`, making batch/non-interactive use awkward.
- Fixed-size filename buffers (`256`) can truncate displayed or opened paths.
- Passwords passed on the command line are exposed to process listings.

Study notes:
- Extraction logic demonstrates how `unzOpenCurrentFilePassword()`, `unzReadCurrentFile()`, and `unzCloseCurrentFile()` fit together.
- The file includes rudimentary timestamp restoration across platforms.

## `sources/binutils-gdb/zlib/contrib/minizip/minizip.c`
Purpose: command-line zip creation demo utility built on `zip.c`.

Important symbols/configuration:
- CLI flags: `-o`, `-a`, `-0`..`-9`, `-p password`, `-j`.
- Uses `zipOpen2_64()` / `zipOpen64()` and `zipOpenNewFileInZip3_64()`.
- Helper functions `filetime()`, `check_exist_file()`, `getFileCrc()`, `isLargeFile()`.
- Calculates CRC in advance when password encryption is requested.
- `-j` strips directory components from stored archive names.

Dependencies:
- `zip.h`, stdio/libc, optional `iowin32.h`, zlib CRC function `crc32_z`.

Integration role:
- Demo client and reference for archive creation, compression-level selection, Zip64 enablement, and optional legacy encryption.

Risks:
- Password encryption again uses legacy ZIP crypto through `zipOpenNewFileInZip3_64()`.
- Command-line passwords are exposed.
- `isLargeFile()` and some diagnostics print `%llu` for `ZPOS64_T`, which assumes a compatible underlying type.
- Interactive overwrite prompting makes automation awkward.
- Fixed `MAXFILENAME` buffers may truncate local metadata handling.

Study notes:
- This is the clearest consumer-side example of minizip write APIs, including Zip64 decision flow and filename normalization.

## `sources/binutils-gdb/zlib/contrib/minizip/minizip.pc.in`
Purpose: pkg-config template for installed minizip consumers.

Important symbols/configuration:
- Exports `libdir`, `includedir=@includedir@/minizip`.
- `Libs: -L${libdir} -lminizip`
- `Libs.private: -lz`
- `Cflags: -I${includedir}`

Dependencies:
- Filled by `configure.ac` / Automake install process.

Integration role:
- Downstream build metadata for linking against the packaged minizip library.

Risks:
- Assumes zlib is a private rather than public link dependency; consumers relying on static linking behavior need to honor `Libs.private`.
- Metadata quality depends entirely on install layout generated by the Autotools build.

Study notes:
- Confirms intended public include path is `.../minizip`, not the parent zlib include root.

## `sources/binutils-gdb/zlib/contrib/minizip/mztools.c`
Purpose: extra utility implementation providing ZIP repair by reconstructing central directory records from local file headers.

Important symbols/configuration:
- `unzRepair()` scans for local header signature `0x04034b50`, copies file data, synthesizes central-directory entries, and writes a final EOCD record.
- Macros `READ_8/16/32` and `WRITE_8/16/32` parse and emit little-endian ZIP structures.

Dependencies:
- stdio, stdlib, string, `zlib.h`, `unzip.h`.

Integration role:
- Optional library functionality beyond normal zip/unzip operations.

Risks:
- Uses 32-bit sizes/offsets (`int`, `uLong`) throughout; not Zip64-aware despite the wider library context.
- Reads each entry’s compressed data into a single heap buffer, which scales poorly for large files.
- Minimal validation; trusts local headers and stops on first malformed/unexpected content.
- Temporary file merge strategy is simple but can duplicate large data and fail late.

Study notes:
- This is a recovery tool, not the main archive reader; correctness goals are best-effort rather than full ZIP feature support.
- It ignores data descriptors and advanced metadata beyond what is needed to reconstruct a basic central directory.

## `sources/binutils-gdb/zlib/contrib/minizip/mztools.h`
Purpose: public declaration for the ZIP repair helper.

Important symbols/configuration:
- Declares `unzRepair(const char* file, const char* fileOut, const char* fileOutTmp, uLong* nRecovered, uLong* bytesRecovered)`.

Dependencies:
- `zlib.h`, `unzip.h`.

Integration role:
- Small extension header exposing non-core minizip tooling.

Risks:
- API uses `uLong` counters, which reinforces the 32-bit limitation visible in `mztools.c`.
- No options struct or callback surface; behavior is fixed.

Study notes:
- Consumers needing repair semantics should review `mztools.c` limitations before treating this as a general-purpose recovery API.

## `sources/binutils-gdb/zlib/contrib/minizip/unzip.c`
Purpose: main Minizip ZIP reader/extractor library implementation with Zip64 support, optional BZIP2 support, and legacy PKWARE decryption.

Important symbols/configuration:
- Internal state types: `unz_file_info64_internal`, `file_in_zip64_read_info_s`, `unz64_s`.
- Endianness readers: `unz64local_getShort`, `unz64local_getLong`, `unz64local_getLong64`.
- Archive discovery: `unz64local_SearchCentralDir`, `unz64local_SearchCentralDir64`.
- Open APIs: `unzOpen`, `unzOpen64`, `unzOpen2`, `unzOpen2_64`.
- File navigation: `unzGoToFirstFile`, `unzGoToNextFile`, `unzLocateFile`, `unzGetFilePos64`, `unzGoToFilePos64`, `unzGetOffset64`, `unzSetOffset64`.
- Extraction/opening: `unzOpenCurrentFile3`, `unzReadCurrentFile`, `unzCloseCurrentFile`, `unzGetLocalExtrafield`.
- Zip64 parsing happens in both central directory and extra field handling.
- `NOUNCRYPT` is force-defined near the top, disabling decryption code unless overridden before preprocessing.
- Optional `HAVE_BZIP2` path uses `bz_stream` and `BZ2_bzDecompress*`.

Dependencies:
- `zlib.h`, `unzip.h`, `ioapi` callback ABI, optional `crypt.h`, optional bzip2 APIs, stdio/stdlib/string/errno.

Integration role:
- Core read-side library for the minizip contrib package and the backend used by `miniunz`.

Risks:
- Complex state machine with many manual seeks and offset calculations; central/local header coherence is critical.
- Decryption is legacy ZIP crypto only.
- Uses many fixed-size conversions from 64-bit to 32-bit in compatibility APIs; callers must choose the 64-bit interfaces for large archives.
- `unzReadCurrentFile()` mixes raw copy, inflate, and optional bzip2 branches; edge-case maintenance burden is high.
- `NOUNCRYPT` being defined in-source is surprising and can change feature expectations depending on build flags.

Study notes:
- `unzOpenInternal()` is the architectural entry point: it wires the callback backend, locates EOCD/Zip64 EOCD, and initializes the archive cursor.
- `unz64local_GetCurrentFileInfoInternal()` is the key metadata parser; it handles the Zip64 extra field upgrade path.
- Read-path study sequence: `unzOpenInternal()` -> `unzGoToFirstFile()` -> `unzOpenCurrentFile3()` -> `unzReadCurrentFile()` -> `unzCloseCurrentFile()`.
