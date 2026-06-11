# Research: sources/binutils-gdb/zlib/contrib/dotzlib/DotZLib/ChecksumImpl.cs

Source group: `group-000668-cb41a0d2ee24`
Grouped report: `Docs/researches/groups/group-000668-cb41a0d2ee24_research.md`

## `sources/binutils-gdb/zlib/contrib/dotzlib/DotZLib/ChecksumImpl.cs`
- Purpose: managed checksum wrappers around zlib `crc32` and `adler32`.
- Important symbols: abstract `ChecksumGeneratorBase`, concrete `CRC32Checksum`, `AdlerChecksum`; both pin managed byte arrays and call into `ZLIB1.dll`.
- Dependencies: `DotZLib.ChecksumGenerator`, `Encoding`, `GCHandle`, and native exports `crc32`/`adler32`.
- Integration role: exposes incremental checksum functionality to .NET callers, consistent with the rest of DotZLib.
- Risks/study notes: native signatures pass the data pointer as `int`, and code uses `AddrOfPinnedObject().ToInt32() + offset`; that is 32-bit-pointer-centric and unsafe on 64-bit CLR. `Update(string)` always UTF-8 encodes, which is an API choice rather than raw byte semantics.
