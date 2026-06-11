# Research: sources/binutils-gdb/zlib/contrib/iostream3/zfstream.cc

Source group: `group-000669-bbdbce75d156`
Grouped report: `Docs/researches/groups/group-000669-bbdbce75d156_research.md`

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
