# Research: sources/binutils-gdb/zlib/contrib/masmx64/bld_ml64.bat

Source group: `group-000669-bbdbce75d156`
Grouped report: `Docs/researches/groups/group-000669-bbdbce75d156_research.md`

## `sources/binutils-gdb/zlib/contrib/masmx64/bld_ml64.bat`
Purpose: Windows batch build script for the x64 MASM contrib objects.

Important symbols/configuration:
- Builds `inffasx64.asm` and `gvmat64.asm` with `ml64.exe`.
- Uses `/Fl` listing output, `/c` compile-only, `/Zi` debug info.

Dependencies:
- Microsoft Macro Assembler for x64 (`ml64.exe`).

Integration role:
- Manual build helper for the AMD64 assembly fast paths.

Risks:
- Hard-coded filenames and toolchain assumptions; no include paths, output directories, or configuration detection.
- No linkage step, so consumers must know how to integrate resulting `.obj` files.

Study notes:
- This script maps directly to the two x64 asm sources: inflate fast path and deflate longest-match fast path.
