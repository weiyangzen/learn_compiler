# Research: sources/bpf-next/drivers/hwtracing/ptt/hisi_ptt.c

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/ptt/hisi_ptt.c`
- Main HiSilicon PTT PCI PMU driver. Handles tuning sysfs, trace DMA buffers, perf AUX streaming, PCI filter discovery/update, interrupt handling, CPU hotplug migration, and PMU registration.
- Important symbols: tuning helpers `hisi_ptt_tune_attr_show/store`; trace control `hisi_ptt_trace_start/end`, `hisi_ptt_update_aux()`, ISR `hisi_ptt_isr`; dynamic filter machinery using notifier + delayed work; perf callbacks `event_init/setup_aux/start/stop/add/del`.
- Dependencies/integration: depends on `hisi_ptt.h` register/config definitions, PCI/MSI, perf PMU APIs, IOMMU checks, and sysfs attribute groups. The PMU exposes format fields for filter/direction/type/format and uses AUX buffers for trace data.
- Risks/study notes: driver assumes direct/identity DMA mappings; filter updates are eventually consistent through FIFO + delayed work; perf session is globally serialized per device (`PERF_PMU_CAP_EXCLUSIVE` plus `pmu_lock`), and interrupt affinity must track tracing CPU to avoid perf context warnings.
