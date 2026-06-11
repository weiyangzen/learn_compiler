# Research: sources/binutils-gdb/zlib/contrib/infback9/infback9.h

Source group: `group-000668-cb41a0d2ee24`
Grouped report: `Docs/researches/groups/group-000668-cb41a0d2ee24_research.md`

## `sources/binutils-gdb/zlib/contrib/infback9/infback9.h`
- Purpose: public header for the Deflate64 callback inflater.
- Important symbols: `inflateBack9`, `inflateBack9End`, `inflateBack9Init_`, and convenience macro `inflateBack9Init(strm, window)`.
- Dependencies: requires `zlib.h` first, since it uses `z_stream`, `in_func`, `out_func`, and zlib calling macros.
- Integration role: defines the contrib-facing ABI for method-9 decoding.
- Risks/study notes: comments explicitly say these patches are unsupported and not tested on 16-bit architectures; callers must provide a full 64K window.
