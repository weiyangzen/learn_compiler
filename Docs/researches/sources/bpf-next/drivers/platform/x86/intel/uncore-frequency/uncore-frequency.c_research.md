# Research: sources/bpf-next/drivers/platform/x86/intel/uncore-frequency/uncore-frequency.c

Source group: `group-003088-68fd7b375601`
Grouped report: `Docs/researches/groups/group-003088-68fd7b375601_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/uncore-frequency/uncore-frequency.c`
Purpose: legacy MSR-based Intel uncore frequency driver that creates one sysfs control point per logical die and performs reads/writes through a selected online “control CPU”. Important symbols: global `uncore_instances`, `uncore_cpu_mask`, CPU hotplug callbacks `uncore_event_cpu_online()/offline()`, MSRs `MSR_UNCORE_RATIO_LIMIT` and `MSR_UNCORE_PERF_STATUS`, and PM resume restore via `uncore_pm_notify()`. Dependencies/integration: uses topology helpers for die/package IDs, `rdmsrq_on_cpu()/wrmsrq_on_cpu()` for remote MSR access, `cpuhp_setup_state()` for lifecycle, and the shared uncore-frequency core for sysfs registration. Risks/study notes: the design assumes one control CPU per die and migrates it on hotplug; `uncore_pm_notify()` returns early on the first invalid entry instead of continuing the loop, which looks like a likely restore bug; unlike TPMI, there is no feature-status or firmware-blocking layer here.
