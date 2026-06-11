# Research: sources/bpf-next/tools/perf/util/hisi-ptt.h

Source group: `group-004553-68870d054020`
Grouped report: `Docs/researches/groups/group-004553-68870d054020_research.md`

## `sources/bpf-next/tools/perf/util/hisi-ptt.h`
- Purpose: public declarations for HiSilicon PTT support.
- Important symbols/config: `HISI_PTT_PMU_NAME`, `HISI_PTT_AUXTRACE_PRIV_SIZE`, `hisi_ptt_recording_init()`, and `hisi_ptt_process_auxtrace_info()`.
- Dependencies/integration: this is the narrow interface between PMU discovery/recording setup and session-time AUXTRACE decoding.
- Study note: only the processing side is visible here; recording implementation is declared but not shown in this prompt.
