# Research: sources/binutils-gdb/zlib/contrib/vstudio/vc12/zlibvc.def

Source group: `group-000670-b522d946470b`
Grouped report: `Docs/researches/groups/group-000670-b522d946470b_research.md`

## `sources/binutils-gdb/zlib/contrib/vstudio/vc12/zlibvc.def`
- Purpose: Visual Studio 2013 export-definition file for the zlib/minizip DLL.
- Important contents: same ordinalized export surface as sibling `.def` files, including both legacy 32-bit and Zip64 minizip entry points.
- Dependencies/config: pure linker metadata, `VERSION 1.3.1`.
- Integration role: ABI pinning for one project generation, likely paired with a vc12 solution/project not shown here.
- Risks/study notes: any change here must stay synchronized with other `vstudio/*/zlibvc.def` copies and actual object code.
