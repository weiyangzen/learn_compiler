# Research: sources/bpf-next/tools/objtool/sync-check.sh

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/objtool/sync-check.sh`
- Purpose: developer script to detect divergence between tool-copied ABI/source files and kernel originals.
- Important symbols/config: `FILES`, `SYNC_CHECK_FILES`, `check()`/`check_2()`, `$SRCARCH` gating.
- Dependencies: shell, `diff`, repository layout assumptions (`../../kernel`, `../../tools`, `../objtool`).
- Integration role: keeps objtool/perf-side copies of kernel headers and x86 decoder sources synchronized.
- Risks/study notes: intentionally prints only warning plus suggested `diff -u`; x86 sync check ignores marked lines with `__ignore_sync_check__`.
