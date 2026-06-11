# Research: sources/bpf-next/drivers/perf/arm-cci.c

Source group: `group-002967-448983bcad4c`
Grouped report: `Docs/researches/groups/group-002967-448983bcad4c_research.md`

## `sources/bpf-next/drivers/perf/arm-cci.c`
Purpose: perf PMU driver for ARM CCI-400/CCI-500/CCI-550 interconnect PMUs.

Important symbols/configuration: `struct cci_pmu_model` encapsulates model-specific counter counts, counter stride, sysfs format/event attributes, event validation, optional special counter allocation, and optional counter-write workaround. CCI-400 uses one fixed cycle counter (`0xff` pseudo-event) plus programmable counters; CCI-5xx supports slave/master/global source encodings and needs `cci5xx_pmu_write_counters()` because power gating can block counter writes unless counters/global PMU are carefully enabled. Core perf methods allocate counters, validate event groups, reserve/free IRQ-backed hardware on first/last event, manage overflow interrupts, and expose `cpumask`, `format`, and `events` sysfs groups.

Dependencies: device tree compatibles, MMIO, shared IRQs, CPU hotplug, perf core, optional secure-access probe path via `platform_has_secure_cci_access()`, and compile-time suboptions `CONFIG_ARM_CCI400_PMU` / `CONFIG_ARM_CCI5xx_PMU`.

Integration role: single driver covering multiple CCI PMU generations with model tables chosen from DT or probed revision.

Risks: uses a global singleton `g_cci_pmu`, so the implementation is effectively single-instance; duplicate IRQ handling and shared interrupts add complexity; group validation simulates counter allocation but not full scheduling optimality; the deprecated compatible path depends on secure register access and revision probing.

Study notes: separate the generic perf plumbing from model-specific event encoding rules. The write-counter workaround for CCI-5xx is the most hardware-specific and easiest place for latent bugs.
