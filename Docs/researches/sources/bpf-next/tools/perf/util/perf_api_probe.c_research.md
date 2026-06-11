# Research: sources/bpf-next/tools/perf/util/perf_api_probe.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/perf_api_probe.c`
- Purpose: probes kernel/perf API feature support by opening small test events with specific attr bits set.
- Important symbols: `perf_can_sample_identifier`, `perf_can_comm_exec`, `perf_can_record_switch_events`, `perf_can_record_text_poke_events`, `perf_can_record_build_id`, `perf_can_record_cgroup`, `perf_can_record_cpu_wide`, `perf_can_aux_sample`, and helpers `perf_do_probe_api`, `perf_probe_api`.
- Dependencies/integration: uses event parsing to synthesize probe evsels, `sys_perf_event_open`, online CPU discovery, and PMU scanning fallback from software events to core PMU events.
- Risks/study notes: static `pid` fallback from `-1` to `0` caches an access-mode decision globally; probing infers support from syscall behavior and errno conventions, so kernel ABI quirks matter.
