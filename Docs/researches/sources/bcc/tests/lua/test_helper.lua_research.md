# Research: sources/bcc/tests/lua/test_helper.lua

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/lua/test_helper.lua`
- Purpose: shared Lua test bootstrap.
- Important symbols/config: rewrites `package.path`, enables global LuaUnit assertions, binds `BCC`/`BPF`, disables `log.enabled`, and returns a `suite(name, f)` helper that registers the suite then `os.exit(LuaUnit.run())`.
- Dependencies: `debug`, `luaunit`, `bcc.init`.
- Integration role: centralizes path setup and test-launch convention for all Lua suites.
- Risks/study notes: immediate `os.exit()` means each file is expected to be a standalone test entry.
