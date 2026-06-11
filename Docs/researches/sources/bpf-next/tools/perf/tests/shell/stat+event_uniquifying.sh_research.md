# Research: sources/bpf-next/tools/perf/tests/shell/stat+event_uniquifying.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/stat+event_uniquifying.sh`
Verifies PMU event-name deduplication/uniquification behavior between `perf list --raw pmu` and `perf list -v --raw pmu`. It detects duplicate-PMU events via suffix stripping (`sed -E 's/_[0-9]+//'`), runs `perf stat -e "$event" -A`, and checks that the non-deduplicated specific PMU name appears in output. Dependencies are raw PMU listing and `perf stat` no-aggregation mode. Integration role is parser/output coverage for duplicate PMU naming. Study note: JSON events are explicitly excluded because `perf list` omits PMU names there.
