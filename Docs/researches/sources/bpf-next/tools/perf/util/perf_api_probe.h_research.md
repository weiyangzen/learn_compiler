# Research: sources/bpf-next/tools/perf/util/perf_api_probe.h

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/perf_api_probe.h`
- Purpose: declares perf API feature probes.
- Important symbols: `perf_can_aux_sample`, `perf_can_comm_exec`, `perf_can_record_cpu_wide`, `perf_can_record_switch_events`, `perf_can_record_text_poke_events`, `perf_can_sample_identifier`, `perf_can_record_build_id`, `perf_can_record_cgroup`.
- Dependencies/integration: used by higher-level record/report code to gate optional features.
- Risks/study notes: API exposes only booleans, so callers cannot distinguish “unsupported” from “probe failed for environment reasons”.
