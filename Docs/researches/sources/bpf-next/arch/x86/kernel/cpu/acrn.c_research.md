# Research: sources/bpf-next/arch/x86/kernel/cpu/acrn.c

Source group: `group-000923-a33962e94028`
Grouped report: `Docs/researches/groups/group-000923-a33962e94028_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/acrn.c`
- Purpose: ACRN hypervisor detection and guest initialization support.
- Important symbols/configuration: `acrn_detect()`, `acrn_init_platform()`, `acrn_x2apic_available()`, `DEFINE_IDTENTRY_SYSVEC(sysvec_acrn_hv_callback)`, `acrn_setup_intr_handler()`, `x86_hyper_acrn`.
- Dependencies: ACRN CPUID base detection, system vector installation, APIC EOI, irq stats, hypervisor callback vector `HYPERVISOR_CALLBACK_VECTOR`, x86 hypervisor registration interface.
- Integration role: registers ACRN as an x86 hypervisor backend, sets TSC/CPU calibration hooks, installs the hypervisor callback interrupt handler, and exports a callback registration API for other kernel components.
- Risks: only one global `acrn_intr_handler` callback pointer; callback execution happens in interrupt context after EOI; x2APIC availability is delegated to a simple feature check.
- Study notes: this is compact glue code; the most important path is detect -> init platform -> sysvec callback dispatch.
