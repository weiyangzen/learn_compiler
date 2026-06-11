# Research: sources/bpf-next/drivers/soc/fsl/qe/qe_ic.c

Source group: `group-003287-407598e20dca`
Grouped report: `Docs/researches/groups/group-003287-407598e20dca_research.md`

## `sources/bpf-next/drivers/soc/fsl/qe/qe_ic.c`
- Driver for the QE interrupt controller: creates an IRQ domain for 64 QE internal sources, programs/reads the QEIC registers, masks/unmasks specific sources, and cascades either one muxed parent IRQ or separate high/low parent IRQs into Linux IRQ handling.
- Important symbols are `struct qe_ic`, the per-source metadata table `qe_ic_info[]`, irq chip ops `qe_ic_unmask_irq`/`qe_ic_mask_irq`, domain ops, and cascade handlers (`qe_ic_cascade_low`, `qe_ic_cascade_high`, `qe_ic_cascade_muxed_mpic`).
- Depends on OF IRQ/domain/platform APIs and QE register layout constants. Integration role is translating QE internal interrupt vectors into Linux virqs for downstream QE peripherals.
- Risks/study notes: only sources present in `qe_ic_info[]` are mappable; reserved entries are rejected. The mask path relies on a memory barrier to reduce spurious interrupts after register writes, which signals hardware ordering sensitivity.
