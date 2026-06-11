# Research: sources/binutils-gdb/zlib/contrib/gcc_gvmat64/gvmat64.S

Source group: `group-000668-cb41a0d2ee24`
Grouped report: `Docs/researches/groups/group-000668-cb41a0d2ee24_research.md`

## `sources/binutils-gdb/zlib/contrib/gcc_gvmat64/gvmat64.S`
- Purpose: alternate AMD64 implementation of `longest_match()`, translated from another assembly source for GCC/XCode use.
- Important symbols/config: exported `longest_match`, `match_init`; Intel syntax with `BEFORE_JMP`/`AFTER_JMP` switches; hard-coded `deflate_state` offsets and `LocalVarsSize`.
- Dependencies: SysV AMD64 ABI as adapted in prologue (`rdi`/`rsi` mapped into internal registers), exact zlib `deflate_state` layout, and assembler support for syntax switching.
- Integration role: another architecture-specific acceleration path for compressor match search, likely maintained separately from `amd64-match.S`.
- Risks/study notes: offset/layout fragility is extreme here, and the file mixes Windows/MS ABI commentary with GCC/Linux/macOS behavior. Some saved registers (`rsi`, `rdi`) are commented out on restore, worth extra scrutiny if this variant is enabled.
