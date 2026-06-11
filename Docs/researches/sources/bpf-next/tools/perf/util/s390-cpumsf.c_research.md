# Research: sources/bpf-next/tools/perf/util/s390-cpumsf.c

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/s390-cpumsf.c`
- Purpose: decodes s390 CPU Measurement Sampling Facility AUX traces during `perf report`, merges them by timestamp with ordinary events, optionally dumps raw data/logs, and synthesizes `PERF_RECORD_SAMPLE` events.
- Important symbols: state structs `s390_cpumsf`/`s390_cpumsf_queue`, dump/validate helpers `s390_cpumsf_validate()/dump()/..._show()`, queue engine `s390_cpumsf_run_decoder()/process_queues()/update_queues()`, sample synthesis `s390_cpumsf_make_event()`, event hooks `s390_cpumsf_process_event()`, `s390_cpumsf_process_auxtrace_event()`, and entrypoint `s390_cpumsf_process_auxtrace_info()`.
- Dependencies/config: depends on perf auxtrace framework, ordered-event delivery, session/machine/sample APIs, s390 ABI headers, config key `auxtrace.dumpdir`, and itrace options in session.
- Integration role: architecture-specific auxtrace backend registered off `PERF_RECORD_AUXTRACE_INFO`, feeding synthesized samples into normal perf session delivery so UI/reporting can treat AUX-derived samples like ordinary ones.
- Risks: timestamp synchronization is page-trailer based, so malformed trailer data can stall or misorder decode; queue/logfile behavior is stateful per CPU; old hardware fallback descriptor sizes are hardcoded by machine family; `data_queued`/pipe handling assumes auxtrace index/event ordering conventions.
- Study notes: decoder only supports a narrow itrace option subset; unsupported itrace features are rejected up front. Loss events from truncated AUX buffers are converted into synthesized auxtrace errors.
