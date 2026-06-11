# Research: sources/bpf-next/lib/test_fortify/test_fortify.sh

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fortify/test_fortify.sh`
- Purpose: build harness that treats each fortify testcase as “should warn/fail,” then validates either compiler diagnostics or unresolved fortify helper symbols with `nm`.
- Important symbols/config: derives `FILE`, `FUNC`, and expected symbol `WANT="__${FILE%%-*}"`; uses `LANG=C`; success path logs `ok: ...`; failure path records missing warning/symbol.
- Dependencies/config: shell, compiler, `nm`, regex matching of GCC/Clang error text, temp-file cleanup via `trap`.
- Integration role: the Makefile’s executor for all fortify negative tests.
- Risks/study notes: intentionally tolerant of compiler differences by accepting either build failure with warning text or successful compile with unresolved fortify helper. Filename conventions directly drive expected symbol names.
