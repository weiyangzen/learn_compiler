# Research: sources/bpf-next/tools/perf/util/parse-branch-options.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/parse-branch-options.c`
- Purpose: parses branch sampling filter strings for CLI options.
- Important symbols: `branch_modes[]`, `parse_branch_str`, `parse_branch_stack`.
- Dependencies/integration: maps human-readable tokens to `PERF_SAMPLE_BRANCH_*` bits and is used by parse-options handlers and event-term parsing.
- Risks/study notes: `parse_branch_str` ORs into the caller-provided mode without clearing it; `parse_branch_stack` explicitly rejects double specification (`-b` plus `-j`).
