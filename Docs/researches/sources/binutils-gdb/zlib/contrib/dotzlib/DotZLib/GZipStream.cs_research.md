# Research: sources/binutils-gdb/zlib/contrib/dotzlib/DotZLib/GZipStream.cs

Source group: `group-000668-cb41a0d2ee24`
Grouped report: `Docs/researches/groups/group-000668-cb41a0d2ee24_research.md`

## `sources/binutils-gdb/zlib/contrib/dotzlib/DotZLib/GZipStream.cs`
- Purpose: `System.IO.Stream` wrapper over zlib `gz*` file APIs.
- Important symbols: P/Invokes for `gzopen/gzclose/gzwrite/gzread/gzgetc/gzputc`; overrides `Read`, `Write`, `ReadByte`, `WriteByte`, and capability properties.
- Dependencies: `Stream`, `IOException`, `GCHandle`, native `ZLIB1.dll`.
- Integration role: file-oriented managed convenience API distinct from the raw streaming codec wrappers.
- Risks/study notes: same 32-bit interop issue as elsewhere: `AddrOfPinnedObject().ToInt32() + offset` truncates pointers on 64-bit. `Flush()` intentionally does nothing, which is documented but surprising for callers. No seek/length support.
