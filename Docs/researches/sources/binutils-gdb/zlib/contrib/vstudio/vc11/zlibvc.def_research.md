# Research: sources/binutils-gdb/zlib/contrib/vstudio/vc11/zlibvc.def

Source group: `group-000670-b522d946470b`
Grouped report: `Docs/researches/groups/group-000670-b522d946470b_research.md`

## `sources/binutils-gdb/zlib/contrib/vstudio/vc11/zlibvc.def`
- Purpose: same export-definition role as the vc10 file, but for the Visual Studio 2012-era project set.
- Important contents: identical visible export list and ordinals, including zlib core, `gz*`, `unz*`, `zip*`, Win32 filefunc helpers, and newer CRC combine helpers through ordinals 176–178.
- Dependencies/config: `VERSION 1.3.1`; consumed by the VS linker.
- Integration role: preserves a consistent DLL ABI across Visual Studio project generations.
- Risks/study notes: because the content is duplicated across VS versions, drift between `.def` copies is the main maintenance hazard.
