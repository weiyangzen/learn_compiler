# Research: sources/binutils-gdb/zlib/contrib/iostream2/zstream.h

Source group: `group-000669-bbdbce75d156`
Grouped report: `Docs/researches/groups/group-000669-bbdbce75d156_research.md`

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
