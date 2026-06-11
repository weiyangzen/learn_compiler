# Research: sources/bpf-next/drivers/perf/arm_cspmu/arm_cspmu.c

Source group: `group-002968-059ec8e8f360`
Grouped report: `Docs/researches/groups/group-002968-059ec8e8f360_research.md`

## `sources/bpf-next/drivers/perf/arm_cspmu/arm_cspmu.c`
- Purpose: generic uncore perf driver for MMIO Arm CoreSight PMU architecture devices, with dynamic vendor/backend extension support and ACPI APMT or DT CPU association handling.
- Important symbols/configuration: `struct arm_cspmu`, `arm_cspmu_hw_events`, `arm_cspmu_impl_ops/match`; counter-width helpers (`counter_size`, `counter_mask`, `use_64b_counter_reg`); PMU lifecycle in `arm_cspmu_device_probe()`, `arm_cspmu_register_pmu()`, event callbacks, IRQ overflow handler, CPU hotplug ownership migration.
- Dependencies/integration: depends on platform resources, optional page-1 counter window, ACPI APMT metadata, OF `cpus` phandles, perf uncore APIs, and vendor backends registered via module callbacks. Backend loading can be immediate or deferred via `request_module_nowait()`.
- Risks/constraints: many semantics are delegated to firmware/APMT flags, especially atomic 64-bit MMIO access and CPU affinity mapping; event placement distinguishes logical versus physical counter indices, including remapping the cycle counter to logical tail; validation is partly generic and partly backend-defined, so backend bugs can violate shared hardware filter invariants.
- Study notes: this file is the core abstraction layer. The most important seams are `impl.ops` overrides, attribute-group allocation, and the distinction between generic filter registers (`PMEVFILTR/PMEVFILT2R/PMCCFILTR`) and backend-specific aux/filter behavior.
