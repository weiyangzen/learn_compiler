# Research: sources/bpf-next/tools/perf/arch/arm64/util/hisi-ptt.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm64/util/hisi-ptt.c`
- Purpose: HiSilicon PTT auxtrace recording backend.
- Important symbols: metadata size/fill, AUX mmap sizing, recording options, reference clock, init/free functions.
- Dependencies: perf auxtrace/event/session/PMU infrastructure, `rdtsc()` abstraction, page-size helpers.
- Integration role: configures one PTT event as full auxtrace, front-loads it in evlist, adds dummy tracking event, and emits minimal session metadata.
- Risks/study notes: only one PTT event is supported; error string `"HISI_PTT_PMU_NAME "x"` looks slightly awkward but functional; metadata is intentionally small compared with ETM/SPE.
