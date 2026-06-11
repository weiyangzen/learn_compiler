# Research: sources/bpf-next/arch/s390/kernel/perf_cpum_cf.c

Source group: `group-000868-343971c70d63`
Grouped report: `Docs/researches/groups/group-000868-343971c70d63_research.md`

## `sources/bpf-next/arch/s390/kernel/perf_cpum_cf.c`
Purpose: s390 PMU driver for the CPU-measurement Counter Facility, supporting both normal perf counters and full counter-set extraction through a special PMU and `/dev/hwctr`.

Important symbols/configuration: counter-set enum `cpumf_ctr_set`; per-CPU state `struct cpu_cf_events`; root allocator `cpu_cf_root`; main PMU `cpumf_pmu`; diagnostic event constant `PERF_EVENT_CPUM_CF_DIAG`; special PMU `cf_diag`; misc device `/dev/hwctr` (`S390_HWCTR_DEVICE`); hotplug hooks `cpum_cf_online_cpu`/`_offline_cpu`.

Dependencies: s390 counter instructions (`stcctm`, `ecctr`, `lcctl`, `qctri`), perf PMU core, external interrupt registration for measurement alerts, debugfs-like s390 debug buffer, CPU hotplug, miscdevice/ioctl infrastructure, authorized counter-set control bits from firmware query info.

Integration role: exposes raw and hardware perf events, a sampled “CF_DIAG” event carrying raw counter-set snapshots, and a parallel userland extraction path via `/dev/hwctr`; shares per-CPU facility ownership between perf events and device sessions through refcounted bookkeeping and `dev_state`/`state` masks.

Risks: concurrency is intricate: perf events, `/dev/hwctr`, and CPU hotplug all share the same per-CPU facility state; authorization changes can arrive asynchronously via measurement alerts; counter sets are enabled/disabled at set granularity, so unrelated events in the same set interact; buffer sizing and record packing are architecture-specific and must stay aligned with counter-set size/version rules.

Study notes: read in layers: allocation/refcounting (`cpum_cf_alloc*`), perf event lifecycle (`event_init`/`add`/`start`/`stop`), full counter-set sampling (`cfdiag_*`), then `/dev/hwctr` ioctl session management. This file is both a PMU driver and a user-visible binary interface implementation.
