# Research: sources/bpf-next/tools/perf/tests/shell/lib/stat_output.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/lib/stat_output.sh`
Shared shell helper for `perf stat` output-format tests. Key symbols are `ParanoidAndNotRoot`, a family of `check_*` runners that invoke `perf stat` with specific modes, and `check_for_topology`, which gates topology-dependent modes by reading `/sys/devices/system/cpu/*/topology/physical_package_id`. It depends on `perf`, a caller-provided `commachecker` function, `/proc/sys/kernel/perf_event_paranoid`, and sysfs topology files. Integration role is library-only: `stat+csv_output.sh` and `stat+std_output.sh` source it to centralize mode coverage. Risks/study notes: many commands rely on global `$2` option injection and unquoted legacy backticks; skip behavior is permission- and topology-sensitive.
