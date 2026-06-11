# Research: sources/bpf-next/include/linux/amd-pmf-io.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/amd-pmf-io.h`
- Purpose: interface for querying AMD Platform Management Framework / MP2 firmware sensor data and NPU metrics.
- Important symbols: `enum sfh_message_type`, `enum sfh_hpd_info`, `struct amd_sfh_info`, `enum laptop_placement`, `struct amd_pmf_npu_metrics`, `amd_get_sfh_info()`, `amd_pmf_get_npu_data()`.
- Dependencies/integration: simple type-only header used by AMD PMF clients and possibly user-facing telemetry/control paths in-kernel.
- Risks/study notes: arrays like `npu_busy[8]` imply multi-engine/slot metrics but semantics are not documented here; callers must rely on implementation docs for units, freshness, and per-index meaning.
