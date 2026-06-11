# Research: sources/bpf-next/tools/perf/util/evsel.c

Source group: `group-004552-3822d00cc400`
Grouped report: `Docs/researches/groups/group-004552-3822d00cc400_research.md`

## `sources/bpf-next/tools/perf/util/evsel.c`
- Purpose: core implementation of `struct evsel`, perf’s high-level event selector wrapper around `perf_evsel`. It owns event naming, config-term application, open/close/read lifecycle, sample parsing, fallback/error handling, and feature detection against kernel/PMU capabilities.
- Important symbols/config:
  - Object extension hook: `perf_evsel__object`, `evsel__object_config()`, `evsel__init()`, `evsel__exit()`.
  - Sample-layout logic: `__evsel__sample_size()`, `evsel__calc_id_pos()`, `evsel__set_sample_bit()`, `evsel__set_sample_id()`.
  - Event creation/cloning: `evsel__new_idx()`, `evsel__clone()`, `evsel__newtp_idx()`.
  - Event naming/aliasing: `evsel__name()`, hardware/software/cache tables, modifier suffix handling.
  - Recording config: `evsel__config()`, `evsel__config_callchain()`, `evsel__apply_config_terms()`, `evsel__set_config_if_unset()`.
  - Open/read path: `evsel__prepare_open()`, `evsel__open_cpu()`, `evsel__read_counter()`, `evsel__read_group()`.
  - Sample decode: `evsel__parse_sample()`, `perf_evsel__parse_id_sample()`, overflow guards.
  - Compatibility/fallback: `evsel__detect_missing_features()`, `evsel__fallback()`, `evsel__open_strerror()`.
- Dependencies: deeply coupled to `evlist`, PMU metadata (`pmu.h`, `pmus.h`), callchain parsing, BPF counters/filters, `perf_event_open`, libtraceevent, tool/hwmon/drm PMU backends, `xyarray`, `hashmap`, and session/environment APIs.
- Integration role: this is the main bridge between parsed perf events and kernel perf ABI. Most higher-level perf commands rely on it to normalize per-event policy before opening FDs and to decode returned records consistently.
- Risks:
  - Very stateful; correctness depends on subtle ordering between global opts, per-event config terms, missing-feature probes, and retries.
  - Sample parsing is ABI-sensitive; any mismatch between `sample_type/read_format` and actual record layout can corrupt decoding despite overflow checks.
  - Feature probing mutates global `perf_missing_features`; behavior is process-global and may hide per-PMU nuance.
  - `evsel__tp_format()` appears to use `PTR_ERR(evsel->tp_format)` after `tp_format` was probed, which is worth auditing.
- Study notes:
  - Read in layers: construction/cloning, config application, open fallback loop, then sample parsing.
  - Track how `sample_type`, `read_format`, and `sample_size/id_pos/is_pos` move together.
  - Group handling, hybrid CPU map remapping, and off-CPU special parsing are non-obvious hotspots.
