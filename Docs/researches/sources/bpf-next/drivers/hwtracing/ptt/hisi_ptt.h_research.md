# Research: sources/bpf-next/drivers/hwtracing/ptt/hisi_ptt.h

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/ptt/hisi_ptt.h`
- Shared types/constants for the HiSilicon PTT driver.
- Important symbols: register map and field masks (`HISI_PTT_TRACE_CTRL_*`, `HISI_PTT_DEVICE_RANGE_*`), PMU config encoding (`HISI_PTT_PMU_*`), and core structs `hisi_ptt_trace_ctrl`, `hisi_ptt_filter_desc`, `hisi_ptt_pmu_buf`, `hisi_ptt`.
- Study note: this header is the behavioral map for both sysfs and perf config ABI.
