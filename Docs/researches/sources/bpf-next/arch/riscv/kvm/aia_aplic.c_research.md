# Research: sources/bpf-next/arch/riscv/kvm/aia_aplic.c

Source group: `group-000860-0232aa94ca88`
Grouped report: `Docs/researches/groups/group-000860-0232aa94ca88_research.md`

## `sources/bpf-next/arch/riscv/kvm/aia_aplic.c`
- Purpose: software model of the guest APLIC MMIO block, including per-source configuration, pending/enabled state, target routing, and MSI generation into IMSIC.
- Important symbols: `struct aplic_irq` stores `sourcecfg`, packed state bits, and `target`; `struct aplic` owns the KVM MMIO device, `domaincfg`, `genmsi`, IRQ count/word count, and IRQ array.
- MMIO model: `aplic_mmio_read_offset()` and `aplic_mmio_write_offset()` decode APLIC register layout using `APLIC_*` offsets and masks; many registers are read-only or write-filtered to match the hardware contract.
- Injection logic: `kvm_riscv_aia_aplic_inject()` updates edge/level source state, converts pending+enabled into MSI delivery, and clears pending on injection; `aplic_update_irq_range()` re-scans all sources after MMIO writes.
- Dependencies: uses `kvm_io_device`, `kvm_io_bus_register_dev()`, and `kvm_riscv_aia_inject_msi_by_id()`; routing target fields are parsed with APLIC hart/guest/EIID masks.
- Integration role: this is the guest-visible interrupt controller frontend for wired IRQ sources, feeding the per-VCPU IMSIC backend.
- Risks/study notes: heavy per-IRQ locking keeps state simple but makes whole-range rescans potentially expensive; `CLRIP` reads expose input state, not pending state, matching this implementation’s interpretation of the spec-visible register behavior; guest index is masked out of `GENMSI` writes.
