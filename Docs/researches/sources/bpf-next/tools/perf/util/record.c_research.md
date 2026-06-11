# Research: sources/bpf-next/tools/perf/util/record.c

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/record.c`
- Purpose: configures recording-related `evlist`/`evsel` attributes, sampling policy, sample-id behavior, and validates/open-tests candidate event strings.
- Important symbols: leader-sampling helpers `evsel__read_sampler()`, `evsel__config_term_mask()`, `evsel__config_leader_sampling()`, top-level `evlist__config()`, rate handling `record_opts__config_freq()` / `record_opts__config()`, capability probe `evlist__can_select_event()`, and CLI parser `record__parse_freq()`.
- Dependencies/config: depends on event parsing, perf_event_open wrapper, AUX/topdown/mem-loads helpers, `record_opts`, `perf_can_*` capability checks, and sysctl `kernel/perf_event_max_sample_rate`.
- Integration role: sits between command-line/options parsing and actual perf_event_attr programming, normalizing sampling semantics for grouped events and sample-id layout.
- Risks: leader-sampling logic is subtle for AUX/memory/topdown groups and can silently zero frequency/period on non-leaders unless explicitly configured; `evlist__can_select_event()` probes by opening one event on one CPU/pid heuristic and may not reflect all runtime contexts.
- Study notes: `sample_identifier` is forced when auxtrace or heterogeneous sample types require reliable id matching; non-inherited recording is forced when no concrete CPU set exists.
