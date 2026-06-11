# Research: sources/bcc/src/lua/CMakeLists.txt

Source group: `group-000074-152b87be3ebd`
Grouped report: `Docs/researches/groups/group-000074-152b87be3ebd_research.md`

## `sources/bcc/src/lua/CMakeLists.txt`
- Purpose: builds LuaJIT-based `bcc-lua` executable only when LuaJIT library and interpreter are found.
- Important symbols/config: finds `LuaJIT`, globs Lua sources, squishes them into `bcc.lua`, byte-compiles to `bcc.o`, links `bcc-lua` with `bcc-lua-static` and optional `COMPILER_NOPIE_FLAG`.
- Dependencies/config: depends on `src/squish.lua`, `squishy`, LuaJIT bytecode compiler `luajit -b`, and current source tree layout.
- Integration role: packages Lua runtime tooling as a standalone executable embedding the Lua sources.
- Risks: `GLOB_RECURSE` can hide dependency drift; bytecode build ties output to LuaJIT availability/version.
