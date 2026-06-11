# Research: sources/bpf-next/tools/perf/tests/shell/inject-callchain.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/inject-callchain.sh`
- Purpose: validates `perf inject --convert-callchain` from DWARF to regular callchains.
- Important symbols/config: records with `--call-graph dwarf`, injects to a new file, then diffs `perf report --no-children -q --percent-limit=1` outputs while ignoring lines mentioning `(inlined)`.
- Dependencies/integration: requires DWARF feature support and working inject/report.
- Risks/study notes: comparison is intentionally approximate; it allows inline-frame differences but flags broader semantic drift.
