# Research: sources/bpf-next/tools/perf/tests/shell/base_probe/test_invalid_options.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/base_probe/test_invalid_options.sh`
- Purpose: checks that invalid or incompatible `perf probe` options are rejected cleanly.
- Important symbols/config: covers missing values for `-a/-d/-L/-V`, tolerated value omission for `-F/-l`, and a matrix of mutually exclusive option combinations.
- Dependencies/integration: shared regex helper scripts and probe command support.
- Risks/study notes: mostly pins argument-parser diagnostics; exact wording changes can break it.
