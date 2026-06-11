# Research: sources/binutils-gdb/zlib/contrib/dotzlib/DotZLib/CodecBase.cs

Source group: `group-000668-cb41a0d2ee24`
Grouped report: `Docs/researches/groups/group-000668-cb41a0d2ee24_research.md`

## `sources/binutils-gdb/zlib/contrib/dotzlib/DotZLib/CodecBase.cs`
- Purpose: shared base class for streaming compressors/decompressors in DotZLib.
- Important symbols: pinned `_inBuffer`/`_outBuffer`, internal `ZStream _ztream`, `DataAvailable` event, `copyInput()`, `resetOutput()`, `Checksum`, disposal pattern.
- Dependencies: `DotZLib.Codec`, `IDisposable`, `GCHandle`, and the `ZStream` definition from `DotZLib.cs`.
- Integration role: central managed/native interop layer that derived codecs use to feed zlib and emit chunks.
- Risks/study notes: disposal is split between managed handle cleanup and abstract codec cleanup; derived `CleanUp()` must tolerate partially initialized state. Event-driven output means consumers must copy data immediately.
