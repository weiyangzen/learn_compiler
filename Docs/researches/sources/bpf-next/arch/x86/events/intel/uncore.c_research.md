# Research: sources/bpf-next/arch/x86/events/intel/uncore.c

Source group: `group-000910-78a280bc8ebc`
Grouped report: `Docs/researches/groups/group-000910-78a280bc8ebc_research.md`

## `sources/bpf-next/arch/x86/events/intel/uncore.c`
- Purpose: core framework for Intel uncore PMUs across MSR, PCI, MMIO, and discovery-backed platforms.
- Important symbols/config: global uncore type arrays (`uncore_msr_uncores`, `uncore_pci_uncores`, `uncore_mmio_uncores`), box/PMU registration helpers, event scheduling/constraints (`uncore_assign_events`, `uncore_get_constraint`), CPU hotplug migration, PCI probe/remove, and platform dispatch in `intel_uncore_init()`.
- Dependencies: `uncore.h`, discovery support, PCI subsystem, perf PMU registration, CPU topology/die mapping, hrtimer polling for counters without interrupts, and platform-specific init callbacks declared in headers.
- Integration role: this is the common orchestrator. Platform files populate `intel_uncore_type` tables; this file allocates boxes, binds them to dies/CPUs/devices, registers PMUs, and mediates perf event lifecycle.
- Risks: shared-reg constraint bookkeeping is stateful and lock-sensitive; CPU hotplug migration and PCI disappearance paths can race with active events; partial initialization error paths are long and easy to leak or double-unregister.
- Study notes: read in layers: `intel_uncore_init()` platform selection, then `uncore_type_init()` object construction, then `uncore_pmu_event_init/add/start/stop`, then hotplug/context migration. The framework assumes one collecting CPU per die/package.
