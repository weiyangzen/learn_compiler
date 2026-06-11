# Research: sources/bpf-next/tools/perf/tests/shell/stat_all_pfm.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/stat_all_pfm.sh`
Inventory test for all libpfm4 events exposed through `perf list --raw-dump pfm`. It skips uncore events, ignores invalid-or-missing unit-mask parse failures, runs `perf stat --pfm-events`, and retries with a longer workload when the event name is not printed. Dependencies are `HAVE_LIBPFM` builds and libpfm event metadata. Integration role is parser/runtime coverage for pfm-backed event aliases. Risk: successful command exit is not sufficient; the test also requires the event to appear in output.
