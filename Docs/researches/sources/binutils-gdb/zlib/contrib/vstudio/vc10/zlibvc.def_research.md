# Research: sources/binutils-gdb/zlib/contrib/vstudio/vc10/zlibvc.def

Source group: `group-000670-b522d946470b`
Grouped report: `Docs/researches/groups/group-000670-b522d946470b_research.md`

## `sources/binutils-gdb/zlib/contrib/vstudio/vc10/zlibvc.def`
- Purpose: Windows module-definition file declaring exported zlib, minizip unzip, and minizip zip symbols with stable ordinals for the Visual Studio 2010 build.
- Important contents: exports core compression APIs (`deflate*`, `inflate*`, `crc32*`, `gz*`), minizip APIs (`unz*`, `zip*`), filefunc helpers, and later-added functions grouped by zlib version comments.
- Dependencies/config: `LIBRARY`, `VERSION 1.3.1`, and explicit ordinals; this is linker/ABI configuration, not C source.
- Integration role: fixes DLL export surface and ordinal compatibility for Windows consumers expecting `zlibwapi`/`zlib1`-style symbols.
- Risks/study notes: ordinal stability matters; any mismatch with compiled implementation or omission/addition without coordination is an ABI break. The minizip exports make these contrib APIs part of the Windows DLL contract here.
