# Research: sources/bpf-next/drivers/iommu/irq_remapping.c

Source group: `group-002054-acea5ef15cdd`
Grouped report: `Docs/researches/groups/group-002054-acea5ef15cdd_research.md`

## `sources/bpf-next/drivers/iommu/irq_remapping.c`
- Purpose: x86 IRQ remapping orchestration layer that parses boot parameters, selects a backend (`intel`, `amd`, `hyperv`), enables/disables remapping, and exposes capability queries.
- Important symbols: global policy state in `irq_remapping_enabled`, `irq_remap_broken`, `disable_sourceid_checking`, `disable_irq_post`, `enable_posted_msi`; backend dispatch via static `remap_ops`.
- Configuration path: early params `nointremap` and `intremap=` parse options like `on`, `off`, `nosid`, `no_x2apic_optout`, `nopost`, and `posted_msi`. These directly mutate boot-time policy before backend setup.
- Enable flow: `irq_remapping_prepare()` picks the first backend whose `prepare()` succeeds; `irq_remapping_enable()` calls backend `enable()` and then patches `x86_apic_ops.restore` to use `irq_remapping_restore_boot_irq_mode()` during crash/restore handling.
- Fault integration: `irq_remap_enable_fault_handling()` registers a dynamic CPU hotplug state and invokes backend `enable_faulting()` per CPU when remapping is active.
- Dependencies/integration: relies on x86 APIC/HPET/processor headers and backend ops declared in `irq_remapping.h`; used during x86 interrupt subsystem bring-up.
- Risks: backend selection is first-success wins, so probe ordering matters. Capability queries are disabled entirely when `disable_irq_post` is set, even if backend supports more than posted interrupts. Global mutable state makes sequencing important during early boot.
- Study notes: this file is policy glue, not hardware programming. Hardware specifics live behind `struct irq_remap_ops`.
