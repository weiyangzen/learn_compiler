# Research: sources/bcc/tests/lua/test_standalone.sh

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/lua/test_standalone.sh`
- Purpose: shell smoke test for the standalone `bcc-lua` executable.
- Important symbols/config: requires built `src/lua/bcc-lua`, checks `ldd` for `luajit`, runs `examples/lua/offcputime.lua` via `sudo`.
- Dependencies: bash, `ldd`, `sudo`, example probe script, built binary.
- Integration role: verifies executable packaging and dynamic linkage, not just Lua module importability.
- Risks/study notes: environment-heavy and destructive to cwd-local `probe.lua` / `libbcc.so`; skips rather than fails if `bcc-lua` is absent.
