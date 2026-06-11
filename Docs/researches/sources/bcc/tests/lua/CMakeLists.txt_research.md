# Research: sources/bcc/tests/lua/CMakeLists.txt

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/lua/CMakeLists.txt`
- Purpose: registers Lua test targets conditionally.
- Important symbols/config: `find_program(LUAJIT ...)`, `find_program(BUSTED ...)`, `RUN_LUA_TESTS`, `TEST_WRAPPER`; most tests run with `sudo`, `test_standalone.sh` runs from `${CMAKE_BINARY_DIR}`.
- Integration role: defines the Lua test matrix and module search paths for busted.
- Risks/study notes: heavy runtime dependencies and privilege requirements; tests silently disappear when `RUN_LUA_TESTS`/`LUAJIT` are absent.
