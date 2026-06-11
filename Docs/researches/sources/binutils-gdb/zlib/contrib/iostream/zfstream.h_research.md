# Research: sources/binutils-gdb/zlib/contrib/iostream/zfstream.h

Source group: `group-000668-cb41a0d2ee24`
Grouped report: `Docs/researches/groups/group-000668-cb41a0d2ee24_research.md`

## `sources/binutils-gdb/zlib/contrib/iostream/zfstream.h`
- Purpose: declarations for the old C++ gzip stream wrapper classes and manipulators.
- Important symbols: `gzfilebuf`, `gzfilestream_common`, `gzifstream`, `gzofstream`, and template manipulator helper `gzomanip<T>`.
- Dependencies: `<fstream.h>` and `zlib.h`.
- Integration role: public header for the contrib iostream adapter layer, exposing stream-like gzip file I/O and runtime compression parameter changes.
- Risks/study notes: API is tied to pre-standard iostream headers and inheritance patterns. `seekoff()` is declared but effectively unsupported, so this wrapper is stream-like rather than full random-access file I/O.
