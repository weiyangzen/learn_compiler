# Research: sources/bpf-next/tools/perf/arch/s390/util/auxtrace.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/s390/util/auxtrace.c`
**Purpose:** Auxtrace support for s390 CPU Measurement Sampling Facility diagnose mode. **Key symbols/config:** looks for an event with `attr.config == PERF_EVENT_CPUM_SF_DIAG`; `cpumsf_recording_options()` forces `full_auxtrace` and sizes AUX pages based on requested frequency; `auxtrace_info->type = PERF_AUXTRACE_S390_CPUMSF`. **Dependencies/integration:** hooks into perf record/session auxtrace plumbing and `evlist` iteration. **Risks/study notes:** only diagnose mode triggers auxtrace here; sizing heuristics assume default frequency-to-buffer scaling.
