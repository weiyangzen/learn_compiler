# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-trbe.c

Source group: `group-001904-52fab8b140af`
Grouped report: `Docs/researches/groups/group-001904-52fab8b140af_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-trbe.c`
- Purpose: Arm TRBE per-CPU sink driver for perf-based self-hosted trace capture, including AUX ring-buffer management, IRQ-driven wrap handling, CPU hotplug registration, and erratum workarounds.
- Important symbols: `struct trbe_buf`, `struct trbe_cpudata`, `struct trbe_drvdata`; erratum bitmap machinery (`TRBE_WORKAROUND_*`); buffer-limit logic in `compute_trbe_buffer_limit()` and `trbe_normal_offset()`; IRQ path `arm_trbe_irq_handler()`; per-CPU CoreSight sink registration.
- Dependencies/integration: tightly coupled to perf AUX buffers (`perf_output_handle`), self-hosted trace helpers, TRBE sysregs from `coresight-trbe.h`, KVM TRBE trapping helpers, CPU hotplug, and per-CPU IRQ affinity.
- Risks/study notes: this is the most subtle file in the set. Correctness hinges on alignment, wrap/fill semantics, IRQ/update_buffer races, and erratum-specific buffer reshaping. Study the comments around overwrite/write-out-of-range workarounds first; they explain the design.
