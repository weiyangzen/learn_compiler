# Research: sources/bpf-next/arch/x86/kvm/svm/avic.c

Source group: `group-000939-231462bd4703`
Grouped report: `Docs/researches/groups/group-000939-231462bd4703_research.md`

## `sources/bpf-next/arch/x86/kvm/svm/avic.c`
- Purpose: implements AMD AVIC/x2AVIC support for SVM guests, covering VMCB programming, posted-interrupt delivery, APIC ID table management, IOMMU GA log integration, and AVIC lifecycle during vCPU run/block transitions.
- Important symbols/configuration: `avic`, `enable_ipiv`, `force_avic` module params; `AVIC_GATAG()` encodes VM ID plus `vcpu_idx`; `x2avic_enabled`/`x2avic_max_physical_id` gate x2APIC-aware behavior; per-VM state lives in `struct kvm_svm` tables `avic_logical_id_table` and `avic_physical_id_table`.
- Core flow: `avic_vm_init()` allocates logical-ID table and unique VM ID, `avic_alloc_physical_id_table()` allocates physical-ID table, `avic_init_vmcb()` installs backing/logical/physical table addresses, `avic_activate_vmcb()` and `avic_deactivate_vmcb()` toggle AVIC bits/intercepts, `avic_vcpu_load()/put()` keep physical-ID table and IRTE affinity in sync with scheduling/blocking.
- Interrupt integration: `avic_ga_log_notifier()` maps IOMMU GA log tags back to `kvm_svm`/`vcpu` and wakes blocked targets; `avic_pi_update_irte()` programs posted-interrupt metadata via `irq_set_vcpu_affinity()`; `avic_update_iommu_vcpu_affinity()` updates existing IRTEs when AVIC state or blocking state changes.
- Delivery handling: `avic_incomplete_ipi_interception()` emulates or completes IPIs when hardware AVIC delivery fails; `avic_kick_target_vcpus_fast()` uses physical/logical APIC tables for direct wakeup, falling back to `avic_kick_target_vcpus()` full vCPU scan.
- Dependencies: tightly coupled to LAPIC helpers, VMCB intercept helpers, AMD IOMMU guest-assist APIs, KVM APICv inhibit reasons, and x2APIC MSR interception setup.
- Risks: VM ID allocation is global and hash-based, so correctness depends on lock discipline and wraparound collision checks; physical-ID table logic assumes `vcpu_id == APIC ID` when AVIC is active; several paths rely on subtle run/block ordering and synthetic `GA_LOG_INTR` state; erratum handling disables IPI virtualization on family `0x17`.
- Study notes: pay attention to the distinction between guest physical APIC ID, `vcpu_id`, and `vcpu_idx`; hybrid AVIC mode is intentional for x2APIC guests; the comments around blocking, GA log interrupts, and doorbells explain the concurrency model better than the code alone.
