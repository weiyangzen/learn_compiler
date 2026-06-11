# Research: sources/binutils-gdb/zlib/os400/zlib.inc

Source group: `group-000673-7331ecb4d131`
Grouped report: `Docs/researches/groups/group-000673-7331ecb4d131_research.md`

## `sources/binutils-gdb/zlib/os400/zlib.inc`
- Purpose: ILE RPG include file exposing zlib constants, data structures, and procedure prototypes to OS/400 RPG code.
- Important symbols/configuration: hardcodes version constants (`ZLIB_VERSION '1.3.1'`), zlib status/flush/compression constants, `z_stream` DS layout, pointer-like aliases (`gzFile`, `gz_headerp`), and large sets of `PR` prototypes mapping to `extproc(...)`.
- Dependencies/integration: acts as the non-C ABI layer for the OS/400 port; comments note RPG callers must pass explicit version string and stream size for macro-based init APIs (`inflateInit`, `deflateInit`, etc.).
- Risks/study notes: this file is ABI-sensitive because structure layout and integer widths must match C headers; it exposes many advanced/internal functions (`inflateUndermine`, `inflateCodesUsed`, `deflateResetKeep`), so drift from upstream headers is a maintenance hazard.
