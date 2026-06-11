# Research: sources/bpf-next/include/linux/irqchip/arm-gic-v4.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqchip/arm-gic-v4.h`
Purpose: GICv4 virtualization support API and state structures for VPE/VLPI management. Important symbols: `struct its_vm`, `struct its_vpe`, `struct its_vlpi_map`, `enum its_vcpu_info_cmd_type`, `struct its_cmd_info`, and operations like `its_map_vlpi()`, `its_make_vpe_resident()`, `its_init_v4()`. Dependencies: ITS/GIC domain code, KVM-facing VPE concepts, fwnodes, irqdomains, pages, atomics, and spinlocks. Risks/study notes: concurrency is explicit in the lock-order comments (`vmapp_lock -> vpe_lock -> vmovp_lock`), and structure comments show the file is tightly coupled to virtualization residency and doorbell delivery semantics.
