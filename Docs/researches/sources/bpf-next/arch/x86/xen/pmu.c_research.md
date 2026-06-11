# Research: sources/bpf-next/arch/x86/xen/pmu.c

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/x86/xen/pmu.c`
Purpose: Xen virtual PMU support for x86; maps Xen shared PMU pages into Linux perf/MSR flows, handles PMU IRQs, guest attribution, and suspend-safe per-CPU state.
Key pieces: per-CPU `struct xenpmu xenpmu_shared`; vendor init in `xen_pmu_arch_init()`; MSR classifiers `is_amd_pmu_msr()`/`is_intel_pmu_msr()`; emulation paths `xen_*_pmu_emulate()`; reads via `xen_read_pmc()`; IRQ entry `xen_pmu_irq_handler()`; lifecycle `xen_pmu_init()`/`xen_pmu_finish()`.
Integration/risk/study: depends on Xen hypercalls (`HYPERVISOR_xenpmu_op`), Xen PMU ABI structs, perf callbacks, and x86 MSR layout; correctness hinges on `XENPMU_IRQ_PROCESSING` gating, vendor-specific counter geometry, and shared-page offsets via `field_offset()`.
