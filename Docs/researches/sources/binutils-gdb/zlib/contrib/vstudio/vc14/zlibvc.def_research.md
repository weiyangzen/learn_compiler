# Research: sources/binutils-gdb/zlib/contrib/vstudio/vc14/zlibvc.def

Source group: `group-000670-b522d946470b`
Grouped report: `Docs/researches/groups/group-000670-b522d946470b_research.md`

## `sources/binutils-gdb/zlib/contrib/vstudio/vc14/zlibvc.def`
- Purpose: Visual Studio 2015 export-definition file for the Windows zlib DLL.
- Important contents: same stable export map and ordinals as vc10/vc11/vc12, including minizip support and post-1.2.12 CRC combine helpers.
- Dependencies/config: linker-facing `.def`, `VERSION 1.3.1`.
- Integration role: enables consistent DLL names/ordinals across compiler versions while keeping the same public symbol contract.
- Risks/study notes: the repeated manual lists are easy to desynchronize; ordinals are the compatibility-critical data, not just names.
