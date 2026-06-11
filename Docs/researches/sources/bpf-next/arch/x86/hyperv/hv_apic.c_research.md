# Research: sources/bpf-next/arch/x86/hyperv/hv_apic.c

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/hyperv/hv_apic.c`
- Purpose: Hyper-V-specific APIC hooks for enlightened IPI delivery and APIC register access.
- Important symbols/config: `hv_apic_icr_read/write`, `hv_apic_read/write`, `hv_apic_eoi_write`, `__send_ipi_mask[_ex]`, `__send_ipi_one`, and `hv_apic_init()`. Uses Hyper-V hints `HV_X64_CLUSTER_IPI_RECOMMENDED`, `HV_X64_APIC_ACCESS_RECOMMENDED`, and `HV_X64_EX_PROCESSOR_MASKS_RECOMMENDED`.
- Dependencies/integration: patches global `apic` callbacks, uses per-CPU hypercall input buffers, VP-number translation helpers, and Hyper-V synthetic MSRs/hypercalls. Falls back to original APIC methods on unsupported cases.
- Risks/study notes: vector range checks and VP-set representability drive fallback behavior. x2APIC mode deliberately avoids Hyper-V-specific read/write/ICR accessors except EOI, because field layout differs. Lazy EOI relies on `hv_vp_assist_page`.
