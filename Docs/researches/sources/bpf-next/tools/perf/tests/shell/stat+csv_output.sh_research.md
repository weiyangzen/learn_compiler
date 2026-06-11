# Research: sources/bpf-next/tools/perf/tests/shell/stat+csv_output.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/stat+csv_output.sh`
CSV linter for `perf stat` output across multiple modes. It sources `lib/stat_output.sh`, defines `commachecker` to count occurrences of a custom separator `@`, sets expected field counts per mode, then runs the shared `check_*` helpers with `-x@ -o <file>`. Dependencies are the shared stat helper and platform-sensitive topology gating. Integration role is format regression coverage for CSV column counts. Risks/study notes: the checker ignores comments/blank lines but still couples tightly to output shape; `s390x` gets special field-count tolerance.
