# Research: sources/binutils-gdb/zlib/contrib/inflate86/inffast.S

Source group: `group-000668-cb41a0d2ee24`
Grouped report: `Docs/researches/groups/group-000668-cb41a0d2ee24_research.md`

## `sources/binutils-gdb/zlib/contrib/inflate86/inffast.S`
- Purpose: standalone x86 assembly implementation of `inflate_fast()`, with optional MMX and runtime MMX detection.
- Important symbols/config: exported `inflate_fast`, optional global `inflate_fast_use_mmx`, string literals for zlib error messages, hard-coded `z_stream` and `inflate_state` offsets.
- Dependencies: 32-bit x86 ABI, gas object-format conditionals (`GAS_COFF`/`GAS_ELF`), and exact zlib internal struct layouts.
- Integration role: alternate assembly fast path for inflate, with separate MMX/non-MMX code generation and runtime selection.
- Risks/study notes: strongest maintenance hazard is the baked-in offsets into zlib internals. Runtime MMX detection is Intel-specific and intentionally conservative; portability and long-term compiler/toolchain compatibility are weak.
