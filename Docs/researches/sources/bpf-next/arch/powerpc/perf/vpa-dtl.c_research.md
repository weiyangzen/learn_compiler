# Research: sources/bpf-next/arch/powerpc/perf/vpa-dtl.c

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/perf/vpa-dtl.c`
Purpose: perf PMU exposing hypervisor Dispatch Trace Log data as AUX-buffer samples for shared LPAR systems.
Key symbols/config: DTL event codes (`DTL_CEDE/PREEMPT/FAULT/ALL`), `struct vpa_dtl`, `struct vpa_pmu_buf`, `vpa_dtl_dump_sample_data()`, hrtimer polling path, AUX setup/free hooks, `vpa_dtl_pmu`.
Dependencies/integration: gated by `CONFIG_PPC_SPLPAR`, depends on `asm/dtl.h`, hypervisor VPA/DTL registration (`register_dtl`, `lppaca_of`), perf AUX APIs, and shared `dtl_access_lock`.
Risks/study notes: correctness depends on lock/refcount discipline and ring-buffer accounting; no overflow interrupt exists so polling cadence matters, AUX header embeds boot timebase/frequency once, and buffer wrap/full handling is custom and worth tracing carefully.
