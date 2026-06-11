# Research: sources/bpf-next/tools/perf/util/hisi-ptt.c

Source group: `group-004553-68870d054020`
Grouped report: `Docs/researches/groups/group-004553-68870d054020_research.md`

## `sources/bpf-next/tools/perf/util/hisi-ptt.c`
- Purpose: minimal AUXTRACE backend for HiSilicon PTT. It registers session callbacks, recognizes PTT auxtrace info, reads AUXTRACE event payloads, and dumps packets when trace dumping is enabled.
- Important symbols/config: `struct hisi_ptt` wraps `struct auxtrace`; `hisi_ptt_process_auxtrace_info()` allocates and installs the backend from `perf_record_auxtrace_info`; `hisi_ptt_process_auxtrace_event()` reads the raw payload; `hisi_ptt_evsel_is_auxtrace()` matches evsels by PMU type.
- Dependencies/integration: plugs into perf’s generic auxtrace/session/tool framework, uses the decoder module for packet formatting, and stores only host-machine context (`session->machines.host`).
- Risks/study notes: the implementation is mostly a dump path. `hisi_ptt_process_event()` and flush/free-events hooks are effectively no-ops, and `hisi_ptt_dump()` determines packet type once from the first packet and then assumes the whole buffer shares that format.
