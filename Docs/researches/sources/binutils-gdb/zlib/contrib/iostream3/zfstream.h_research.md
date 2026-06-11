# Research: sources/binutils-gdb/zlib/contrib/iostream3/zfstream.h

Source group: `group-000669-bbdbce75d156`
Grouped report: `Docs/researches/groups/group-000669-bbdbce75d156_research.md`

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
