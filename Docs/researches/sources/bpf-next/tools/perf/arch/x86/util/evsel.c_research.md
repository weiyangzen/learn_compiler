# Research: sources/bpf-next/tools/perf/arch/x86/util/evsel.c

Source group: `group-004438-debde4d4535b`
Grouped report: `Docs/researches/groups/group-004438-debde4d4535b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/util/evsel.c`
- Purpose: x86-specific `evsel` helpers for sampling configuration, perf-metrics grouping, PMU naming, AMD IBS warnings, and architecture-tailored open error messages.
- Important symbols: `arch_evsel__set_sample_weight()` forces `WEIGHT_STRUCT`; `evsel__sys_has_perf_metrics()`/`arch_evsel__must_be_in_group()` identify topdown-capable events; `arch_evsel__hw_name()` formats hybrid-aware hardware event names; `arch_evsel__apply_ratio_to_prev()` programs `config2` `acr_mask` linkage between grouped events.
- AMD-specific path: `arch__post_evsel_config()` warns once if IBS fetch/op events enable L3-miss-only filtering, because hardware resets sampling period internally and skews effective periods. `amd_evsel__open_strerror()` explains unsupported privilege filters for IBS.
- Intel-specific path: `intel_evsel__open_strerror()` upgrades `EINVAL` into actionable messages for topdown misuse, հատկապես duplicated perf-metric events in the same group or slots not being group leader.
- Dependencies: PMU lookup/format APIs, topdown helpers, environment CPU-vendor detection (`x86__is_amd_cpu()`), event list formatting, and generic `evsel` iteration.
- Integration role: this is the x86 policy layer that turns raw perf attributes into correct platform-specific behavior and better diagnostics.
- Risks: many behaviors are PMU-format and vendor dependent. `arch_evsel__apply_ratio_to_prev()` assumes a precise group order and mutates the previous event’s `config2`, so misuse or unexpected preexisting `config2` causes unsupported configurations.
- Study notes: the file mixes several concerns, but the main themes are topdown grouping correctness and vendor-specific ergonomics. The `acr_mask` comments are the best guide for understanding grouped ratio behavior.
