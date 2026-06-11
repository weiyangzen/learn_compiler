# Research: sources/bcc/cmake/FindLuaJIT.cmake

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/cmake/FindLuaJIT.cmake`
- Purpose: locate LuaJIT headers and libraries for Lua-related BCC components.
- Important symbols/deps: searches common prefixes and suffixes for `lua.h` and LuaJIT archives/shared libs; on Unix links `m` and `dl` in addition to LuaJIT.
- Integration/risk/study: older style CMake module with broad path heuristics; main risk is distro naming/layout variation and preference for specific library filenames.
