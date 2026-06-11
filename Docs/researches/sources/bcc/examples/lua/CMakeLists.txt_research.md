# Research: sources/bcc/examples/lua/CMakeLists.txt

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/lua/CMakeLists.txt`
- Purpose: installs Lua examples and their companion C source files.
- Key symbols/config: `file(GLOB C_FILES *.c)` and `file(GLOB LUA_FILES *.lua)`; C files are installed as data, Lua files as executables.
- Integration/risk/study notes: packaging-only; globbing means newly added files are auto-included.
