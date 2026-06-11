## `sources/binutils-gdb/zlib/configure.ac`
- Purpose: Autoconf entry point for the zlib subtree inside `binutils-gdb`; generates `Makefile` and adapts builds for standalone, target-library, multilib, and cross-host cases.
- Important configuration: `--enable-multilib`, `--with-target-subdir`, `--with-cross-host`, `--with-system-zlib`, `--enable-host-shared`, `--enable-host-pie`; derives `COMPPATH`, `PICFLAG`, `toolexecdir`, and `toolexeclibdir`.
- Dependencies: GNU autotools macros plus GCC/binutils-specific macros such as `GCC_NO_EXECUTABLES`, `GCC_CET_FLAGS`, `GCC_WITH_TOOLEXECLIBDIR`, `AM_ENABLE_MULTILIB`, `AC_PROG_LIBTOOL`.
- Integration role: decides whether this zlib is built as a GCC target library, where it installs, whether CET/PIC flags are propagated, and whether cross builds avoid executable-link probes.
- Risks/study notes: heavily coupled to GCC build machinery; cross-host path logic and multilib-adjusted `CC` handling are easy regression points. `with-system-zlib` is parsed here but no visible logic consumes it in this file.

## `sources/binutils-gdb/zlib/contrib/amd64/amd64-match.S`
- Purpose: AMD64 hand-written implementation of zlib `longest_match()` plus a no-op `match_init`, optimized for deflate match finding.
- Important symbols: exported `longest_match`, `match_init`; hard-coded `MAX_MATCH=258`, `MIN_LOOKAHEAD`, stack slots, and `deflate_state` field offsets like `dsWMask`, `dsPrev`, `dsNiceMatch`.
- Dependencies: ABI assumes SysV AMD64 calling convention (`rdi` state, `rsi` curmatch) and exact `deflate_state` layout from `deflate.h`; optional SSE path is present but disabled with `#undef USE_SSE`.
- Integration role: drop-in accelerated replacement for the hot match-search path in deflate on 64-bit x86.
- Risks/study notes: highest risk is struct-layout drift; the file documents alternate offsets for XCode/macOS variants. Correctness depends on magic constants and exact match-window semantics, so any zlib state layout change can silently corrupt compression.

## `sources/binutils-gdb/zlib/contrib/asm686/match.S`
- Purpose: 32-bit x86 (`i686`) assembly version of `longest_match()` for deflate.
- Important symbols/config: exported `longest_match`, `match_init`; local stack-frame layout; `zlib1222add` compatibility shim for older/newer `deflate_state` layouts.
- Dependencies: 32-bit cdecl ABI and exact offsets into `deflate_state`; uses `.cfi_*` directives for unwind/debug info.
- Integration role: optimized compressor hot path for legacy 32-bit x86 builds, mirroring the C algorithm with aggressive register use and word/dword comparisons.
- Risks/study notes: offset compatibility is manually maintained and version-sensitive. The `zlib1222add` comment is a strong clue that this file lags core zlib evolution and needs validation whenever state fields move.

## `sources/binutils-gdb/zlib/contrib/blast/Makefile`
- Purpose: minimal build/test harness for the `blast` demo decompressor.
- Important configuration: builds `blast` from `blast.c` with `-DTEST`; `test` pipes `test.pk` through the tool and compares against `test.txt`.
- Dependencies: assumes a host `cc`, shell pipeline tools, and `cmp`.
- Integration role: standalone contrib example, not part of the main zlib build system shown here.
- Risks/study notes: hard-coded compiler and no flags/install logic; useful mainly as a smoke test for `blast.c` behavior.

## `sources/binutils-gdb/zlib/contrib/blast/blast.c`
- Purpose: standalone decompressor for PKWare DCL/“explode”-style streams, exposed as `blast()`.
- Important symbols: `struct state`, `bits()`, `decode()`, `construct()`, `decomp()`, and public `blast()`. Huffman tables are built from compact repeat-encoded length tables.
- Dependencies: only standard C headers plus `blast.h`; test mode adds stdio-based `main()`.
- Integration role: self-contained contrib decoder with callback-based I/O, separate from normal zlib inflate paths.
- Risks/study notes: `decomp()` uses process-wide static tables guarded by `static int virgin`, which is not thread-safe. Control flow uses `setjmp`/`longjmp` for out-of-input handling. Error codes distinguish format errors, input exhaustion, and output callback failure.

## `sources/binutils-gdb/zlib/contrib/blast/blast.h`
- Purpose: public interface for the `blast` decompressor.
- Important symbols: callback typedefs `blast_in`, `blast_out`, and `int blast(...)`; documents return codes `2,1,0,-1,-2,-3`.
- Dependencies: none beyond basic C types.
- Integration role: ABI contract for embedding the PKWare DCL decoder in applications.
- Risks/study notes: contract is callback-centric and explicitly supports priming with initial input via `left`/`in`. Output callback must tolerate chunk sizes up to 4096.

## `sources/binutils-gdb/zlib/contrib/dotzlib/DotZLib/AssemblyInfo.cs`
- Purpose: assembly metadata for the `DotZLib` .NET binding.
- Important configuration: title/description/company metadata and `[assembly: AssemblyVersion("1.0.*")]`, which auto-generates build/revision numbers.
- Dependencies: `System.Reflection` and runtime assembly attributes.
- Integration role: packaging/identity metadata for the managed wrapper assembly.
- Risks/study notes: wildcard assembly versioning can make reproducible builds and binding policy harder.

## `sources/binutils-gdb/zlib/contrib/dotzlib/DotZLib/ChecksumImpl.cs`
- Purpose: managed checksum wrappers around zlib `crc32` and `adler32`.
- Important symbols: abstract `ChecksumGeneratorBase`, concrete `CRC32Checksum`, `AdlerChecksum`; both pin managed byte arrays and call into `ZLIB1.dll`.
- Dependencies: `DotZLib.ChecksumGenerator`, `Encoding`, `GCHandle`, and native exports `crc32`/`adler32`.
- Integration role: exposes incremental checksum functionality to .NET callers, consistent with the rest of DotZLib.
- Risks/study notes: native signatures pass the data pointer as `int`, and code uses `AddrOfPinnedObject().ToInt32() + offset`; that is 32-bit-pointer-centric and unsafe on 64-bit CLR. `Update(string)` always UTF-8 encodes, which is an API choice rather than raw byte semantics.

## `sources/binutils-gdb/zlib/contrib/dotzlib/DotZLib/CircularBuffer.cs`
- Purpose: internal byte-ring buffer used by the managed contrib library.
- Important symbols: `_capacity`, `_head`, `_tail`, `_size`, `Put()` overloads, `Get()` overloads, `Size`.
- Dependencies: only `System` and `System.Diagnostics`.
- Integration role: utility container for buffering producer/consumer byte streams inside DotZLib.
- Risks/study notes: simple but O(n) copy loops for block operations, no argument validation beyond `Debug.Assert`, and semantics rely on callers not passing invalid offsets/counts in release builds.

## `sources/binutils-gdb/zlib/contrib/dotzlib/DotZLib/CodecBase.cs`
- Purpose: shared base class for streaming compressors/decompressors in DotZLib.
- Important symbols: pinned `_inBuffer`/`_outBuffer`, internal `ZStream _ztream`, `DataAvailable` event, `copyInput()`, `resetOutput()`, `Checksum`, disposal pattern.
- Dependencies: `DotZLib.Codec`, `IDisposable`, `GCHandle`, and the `ZStream` definition from `DotZLib.cs`.
- Integration role: central managed/native interop layer that derived codecs use to feed zlib and emit chunks.
- Risks/study notes: disposal is split between managed handle cleanup and abstract codec cleanup; derived `CleanUp()` must tolerate partially initialized state. Event-driven output means consumers must copy data immediately.

## `sources/binutils-gdb/zlib/contrib/dotzlib/DotZLib/Deflater.cs`
- Purpose: managed wrapper for zlib deflate compression.
- Important symbols: P/Invoke imports `deflateInit_`, `deflate`, `deflateReset`, `deflateEnd`; public `Add()` and `Finish()`.
- Dependencies: `CodecBase`, `CompressLevel`, `FlushTypes`, native `ZLIB1.dll`, and `Info.Version`.
- Integration role: compressor implementation for DotZLib’s `Codec` abstraction.
- Risks/study notes: `Add()` computes `total = count` but starts `inputIndex = offset`, then loops on `inputIndex < total`; with nonzero `offset` this bounds check is wrong and can skip data or under-process. Error handling only checks `err >= 0`, so zlib error codes are not surfaced as exceptions after initialization.

## `sources/binutils-gdb/zlib/contrib/dotzlib/DotZLib/DotZLib.cs`
- Purpose: core managed API/type definitions for DotZLib.
- Important symbols: `FlushTypes`, interop `ZStream`, public `CompressLevel`, `ZLibException`, `ChecksumGenerator`, `Codec`, `DataAvailableHandler`, and `Info`.
- Dependencies: P/Invoke to `ZLIB1.dll` for `zlibCompileFlags()` and `zlibVersion()`.
- Integration role: foundational ABI mapping layer and public surface consumed by all other DotZLib classes.
- Risks/study notes: `ZStream` is manually marshalled with several native pointer-like fields declared as `uint`, which matches older 32-bit assumptions but is brittle on 64-bit runtimes. `Info` decodes compile flags from zlib’s bitmask and exposes them as managed properties.

## `sources/binutils-gdb/zlib/contrib/dotzlib/DotZLib/GZipStream.cs`
- Purpose: `System.IO.Stream` wrapper over zlib `gz*` file APIs.
- Important symbols: P/Invokes for `gzopen/gzclose/gzwrite/gzread/gzgetc/gzputc`; overrides `Read`, `Write`, `ReadByte`, `WriteByte`, and capability properties.
- Dependencies: `Stream`, `IOException`, `GCHandle`, native `ZLIB1.dll`.
- Integration role: file-oriented managed convenience API distinct from the raw streaming codec wrappers.
- Risks/study notes: same 32-bit interop issue as elsewhere: `AddrOfPinnedObject().ToInt32() + offset` truncates pointers on 64-bit. `Flush()` intentionally does nothing, which is documented but surprising for callers. No seek/length support.

## `sources/binutils-gdb/zlib/contrib/dotzlib/DotZLib/Inflater.cs`
- Purpose: managed wrapper for zlib inflate decompression.
- Important symbols: P/Invokes `inflateInit_`, `inflate`, `inflateReset`, `inflateEnd`; public `Add()` and `Finish()`.
- Dependencies: `CodecBase`, `FlushTypes`, native `ZLIB1.dll`, `Info.Version`.
- Integration role: decompressor implementation for the DotZLib streaming API.
- Risks/study notes: same `inputIndex < total` bug pattern as `Deflater`, so nonzero offsets are likely mishandled. Error codes during `Add()`/`Finish()` are not converted into exceptions after init, which may hide zlib failures.

## `sources/binutils-gdb/zlib/contrib/dotzlib/DotZLib/UnitTests.cs`
- Purpose: optional NUnit tests for DotZLib functionality.
- Important symbols: tests for `CircularBuffer`, checksum generators, `Info`, `Deflater`/`Inflater`, and `GZipStream`; all gated behind `#if nunit`.
- Dependencies: NUnit 2 only when `nunit` is defined; otherwise this file is inert.
- Integration role: contrib validation/examples rather than always-built test coverage.
- Risks/study notes: tests assume `Info.Version == "1.3.1"` and 32-bit sizes, tightly coupling them to a specific native zlib build. Because `#define nunit` is commented out, these tests are excluded by default.

## `sources/binutils-gdb/zlib/contrib/gcc_gvmat64/gvmat64.S`
- Purpose: alternate AMD64 implementation of `longest_match()`, translated from another assembly source for GCC/XCode use.
- Important symbols/config: exported `longest_match`, `match_init`; Intel syntax with `BEFORE_JMP`/`AFTER_JMP` switches; hard-coded `deflate_state` offsets and `LocalVarsSize`.
- Dependencies: SysV AMD64 ABI as adapted in prologue (`rdi`/`rsi` mapped into internal registers), exact zlib `deflate_state` layout, and assembler support for syntax switching.
- Integration role: another architecture-specific acceleration path for compressor match search, likely maintained separately from `amd64-match.S`.
- Risks/study notes: offset/layout fragility is extreme here, and the file mixes Windows/MS ABI commentary with GCC/Linux/macOS behavior. Some saved registers (`rsi`, `rdi`) are commented out on restore, worth extra scrutiny if this variant is enabled.

## `sources/binutils-gdb/zlib/contrib/infback9/infback9.c`
- Purpose: callback-based inflater for PKWare Deflate64 (“method 9”), analogous to `inflateBack()` but with a fixed 64K window.
- Important symbols: `inflateBack9Init_`, `inflateBack9`, `inflateBack9End`, helper macros for bit/input/output handling, optional `makefixed9()` when `MAKEFIXED` is defined.
- Dependencies: zlib internals `zutil.h`, `inflate9.h`, `inftree9.h`, generated `inffix9.h`, and caller-supplied `in_func`/`out_func`.
- Integration role: unsupported contrib decoder extending zlib with Deflate64 support without touching the normal inflate ABI.
- Risks/study notes: state machine and table logic are internal-quality code, not public API-grade stable. Error paths depend on macros and `goto inf_leave`; correctness hinges on `WSIZE=65536` and the generated fixed tables.

## `sources/binutils-gdb/zlib/contrib/infback9/infback9.h`
- Purpose: public header for the Deflate64 callback inflater.
- Important symbols: `inflateBack9`, `inflateBack9End`, `inflateBack9Init_`, and convenience macro `inflateBack9Init(strm, window)`.
- Dependencies: requires `zlib.h` first, since it uses `z_stream`, `in_func`, `out_func`, and zlib calling macros.
- Integration role: defines the contrib-facing ABI for method-9 decoding.
- Risks/study notes: comments explicitly say these patches are unsupported and not tested on 16-bit architectures; callers must provide a full 64K window.

## `sources/binutils-gdb/zlib/contrib/infback9/inffix9.h`
- Purpose: generated fixed Huffman decode tables for Deflate64.
- Important symbols: `static const code lenfix[512]` and `distfix[32]`.
- Dependencies: `code` type from `inftree9.h`; included directly into `infback9.c`.
- Integration role: removes runtime fixed-table construction in normal builds and provides fast direct decode tables.
- Risks/study notes: generated artifact, not hand-maintained source. Any change to `code` layout or fixed-code generation logic requires regeneration.

## `sources/binutils-gdb/zlib/contrib/infback9/inflate9.h`
- Purpose: internal Deflate64 inflate state definitions.
- Important symbols: `inflate_mode` enum and `struct inflate_state` containing 64K window state, dynamic table-building arrays, and `code codes[ENOUGH]`.
- Dependencies: `code` and `ENOUGH` from `inftree9.h`.
- Integration role: shared state contract between `infback9.c` and `inftree9.c`.
- Risks/study notes: marked internal-only; table sizes and buffer dimensions are fixed assumptions for the contrib decoder.

## `sources/binutils-gdb/zlib/contrib/infback9/inftree9.c`
- Purpose: builds canonical Huffman decode tables for Deflate64 inflate.
- Important symbols: `inflate9_copyright`, `inflate_table9()`, local `lbase/lext` and `dbase/dext` tables.
- Dependencies: `zutil.h` and `inftree9.h`.
- Integration role: table generator used by `infback9.c` for dynamic and optional fixed code construction.
- Risks/study notes: table sizing depends on the `ENOUGH_*` constants matching chosen root bits. Returns `-1` for invalid/incomplete codes in cases where normal zlib may distinguish them differently.

## `sources/binutils-gdb/zlib/contrib/infback9/inftree9.h`
- Purpose: header for Deflate64 Huffman decode table machinery.
- Important symbols: `code` entry layout, `ENOUGH_LENS`, `ENOUGH_DISTS`, `ENOUGH`, `codetype`, and `inflate_table9()` declaration.
- Dependencies: zlib-style `FAR` macros/types from surrounding headers.
- Integration role: ABI contract between the Deflate64 table builder and inflater implementation.
- Risks/study notes: comments document that `ENOUGH_*` came from exhaustive search and must be recalculated if root table bits change. That is a key maintenance constraint.

## `sources/binutils-gdb/zlib/contrib/inflate86/inffas86.c`
- Purpose: C wrapper containing large inline assembly implementations of `inflate_fast()` for x86 and AMD64.
- Important symbols/config: local activation-record struct `inffast_ar`, `PAD_AVAIL_IN/PAD_AVAIL_OUT`, architecture-specific asm blocks selected by compiler/target macros.
- Dependencies: zlib internals `zutil.h`, `inftrees.h`, `inflate.h`, `inffast.h`; compiler support for GNU/ICC/MSVC inline asm.
- Integration role: optimized replacement for the hottest inflate decoding loop when enough input/output is available.
- Risks/study notes: extremely ABI/compiler sensitive. The wrapper manually marshals inflate state into a struct consumed by asm and then reconstructs `z_stream`/state afterward; any layout or calling convention mismatch is catastrophic.

## `sources/binutils-gdb/zlib/contrib/inflate86/inffast.S`
- Purpose: standalone x86 assembly implementation of `inflate_fast()`, with optional MMX and runtime MMX detection.
- Important symbols/config: exported `inflate_fast`, optional global `inflate_fast_use_mmx`, string literals for zlib error messages, hard-coded `z_stream` and `inflate_state` offsets.
- Dependencies: 32-bit x86 ABI, gas object-format conditionals (`GAS_COFF`/`GAS_ELF`), and exact zlib internal struct layouts.
- Integration role: alternate assembly fast path for inflate, with separate MMX/non-MMX code generation and runtime selection.
- Risks/study notes: strongest maintenance hazard is the baked-in offsets into zlib internals. Runtime MMX detection is Intel-specific and intentionally conservative; portability and long-term compiler/toolchain compatibility are weak.

## `sources/binutils-gdb/zlib/contrib/iostream/test.cpp`
- Purpose: tiny example program demonstrating the old C++ gzip stream wrapper.
- Important symbols: `gzofstream`, `setcompressionlevel`, `Z_NO_COMPRESSION`, `Z_DEFAULT_COMPRESSION`.
- Dependencies: `zfstream.h` and iostream manipulators/`endl`.
- Integration role: usage sample and ad hoc test for the contrib iostream layer.
- Risks/study notes: writes compressed output to stdout file descriptor `1`; comments expect users to validate with `zcat`. Uses pre-standard iostream conventions from the wrapper API.

## `sources/binutils-gdb/zlib/contrib/iostream/zfstream.cpp`
- Purpose: implementation of old-style C++ streambuf/stream wrappers over zlib `gz*` APIs.
- Important symbols: `gzfilebuf` methods `open/attach/close/underflow/overflow/sync/flushbuf/fillbuf`, plus `gzifstream`/`gzofstream` constructors and `gzfilestream_common`.
- Dependencies: `zfstream.h`, zlib `gzopen/gzdopen/gzclose/gzread/gzwrite/gzsetparams`.
- Integration role: adapts gzip files to C++ iostream-style reading/writing.
- Risks/study notes: uses `<fstream.h>`/classic streambuf APIs, so this is for old toolchains. `seekoff()` is unimplemented, compression level is hard-coded to `9` on open/attach for writable streams, and mode handling is minimal.

## `sources/binutils-gdb/zlib/contrib/iostream/zfstream.h`
- Purpose: declarations for the old C++ gzip stream wrapper classes and manipulators.
- Important symbols: `gzfilebuf`, `gzfilestream_common`, `gzifstream`, `gzofstream`, and template manipulator helper `gzomanip<T>`.
- Dependencies: `<fstream.h>` and `zlib.h`.
- Integration role: public header for the contrib iostream adapter layer, exposing stream-like gzip file I/O and runtime compression parameter changes.
- Risks/study notes: API is tied to pre-standard iostream headers and inheritance patterns. `seekoff()` is declared but effectively unsupported, so this wrapper is stream-like rather than full random-access file I/O.
