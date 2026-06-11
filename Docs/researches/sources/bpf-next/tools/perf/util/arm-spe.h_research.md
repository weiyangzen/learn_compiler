# Research: sources/bpf-next/tools/perf/util/arm-spe.h

Source group: `group-004546-f1285e6392cc`
Grouped report: `Docs/researches/groups/group-004546-f1285e6392cc_research.md`

## `sources/bpf-next/tools/perf/util/arm-spe.h`
- Purpose: declares the public perf-side Arm SPE interface and defines the AUXTRACE metadata layout constants consumed by recording and decoding.
- Important symbols: metadata enums for v1/v2 headers (`ARM_SPE_PMU_TYPE`, `ARM_SPE_HEADER_VERSION`, `ARM_SPE_CPU_MIDR`, `ARM_SPE_CAP_EVENT_FILTER`, etc.), `ARM_SPE_HEADER_CURRENT_VERSION`, and APIs `arm_spe_recording_init()`, `arm_spe_process_auxtrace_info()`, `arm_spe_pmu_default_config()`.
- Dependencies: depends on perf core types (`perf_session`, `perf_pmu`, `perf_event_attr`) and must stay ABI-compatible with the `perf_record_auxtrace_info.priv[]` layout used by producers/consumers.
- Integration role: this header is the contract between SPE recording setup and SPE decoding.
- Risks/study notes: the enum ordering is part of an implicit binary metadata schema; changes here must match both recording-side writers and decoding-side readers.
