# Research: sources/binutils-gdb/zlib/contrib/dotzlib/DotZLib/UnitTests.cs

Source group: `group-000668-cb41a0d2ee24`
Grouped report: `Docs/researches/groups/group-000668-cb41a0d2ee24_research.md`

## `sources/binutils-gdb/zlib/contrib/dotzlib/DotZLib/UnitTests.cs`
- Purpose: optional NUnit tests for DotZLib functionality.
- Important symbols: tests for `CircularBuffer`, checksum generators, `Info`, `Deflater`/`Inflater`, and `GZipStream`; all gated behind `#if nunit`.
- Dependencies: NUnit 2 only when `nunit` is defined; otherwise this file is inert.
- Integration role: contrib validation/examples rather than always-built test coverage.
- Risks/study notes: tests assume `Info.Version == "1.3.1"` and 32-bit sizes, tightly coupling them to a specific native zlib build. Because `#define nunit` is commented out, these tests are excluded by default.
