# Research: sources/binutils-gdb/zlib/contrib/dotzlib/DotZLib/DotZLib.cs

Source group: `group-000668-cb41a0d2ee24`
Grouped report: `Docs/researches/groups/group-000668-cb41a0d2ee24_research.md`

## `sources/binutils-gdb/zlib/contrib/dotzlib/DotZLib/DotZLib.cs`
- Purpose: core managed API/type definitions for DotZLib.
- Important symbols: `FlushTypes`, interop `ZStream`, public `CompressLevel`, `ZLibException`, `ChecksumGenerator`, `Codec`, `DataAvailableHandler`, and `Info`.
- Dependencies: P/Invoke to `ZLIB1.dll` for `zlibCompileFlags()` and `zlibVersion()`.
- Integration role: foundational ABI mapping layer and public surface consumed by all other DotZLib classes.
- Risks/study notes: `ZStream` is manually marshalled with several native pointer-like fields declared as `uint`, which matches older 32-bit assumptions but is brittle on 64-bit runtimes. `Info` decodes compile flags from zlib’s bitmask and exposes them as managed properties.
