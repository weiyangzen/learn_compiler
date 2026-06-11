# Research: sources/bcc/tests/lua/luaunit.lua

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/lua/luaunit.lua`
- Purpose: vendored LuaUnit 3.2 test framework used by Lua tests.
- Important symbols/config: rich assertion library, sorted table comparison, CLI parsing, text/TAP/JUnit outputters, `LuaUnit.run()`, `NodeStatus`, optional global assert export.
- Dependencies: standard Lua libs only.
- Integration role: provides the test harness semantics for all local Lua suites, including discovery (`test*` naming), filtering, and reporting.
- Risks/study notes: this is third-party infrastructure, not BCC logic; changes here affect all Lua tests’ assertion and output behavior.
