# Research: sources/binutils-gdb/zlib/contrib/dotzlib/DotZLib/Inflater.cs

Source group: `group-000668-cb41a0d2ee24`
Grouped report: `Docs/researches/groups/group-000668-cb41a0d2ee24_research.md`

## `sources/binutils-gdb/zlib/contrib/dotzlib/DotZLib/Inflater.cs`
- Purpose: managed wrapper for zlib inflate decompression.
- Important symbols: P/Invokes `inflateInit_`, `inflate`, `inflateReset`, `inflateEnd`; public `Add()` and `Finish()`.
- Dependencies: `CodecBase`, `FlushTypes`, native `ZLIB1.dll`, `Info.Version`.
- Integration role: decompressor implementation for the DotZLib streaming API.
- Risks/study notes: same `inputIndex < total` bug pattern as `Deflater`, so nonzero offsets are likely mishandled. Error codes during `Add()`/`Finish()` are not converted into exceptions after init, which may hide zlib failures.
