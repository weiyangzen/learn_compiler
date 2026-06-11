# Research: sources/bpf-next/arch/loongarch/kvm/intc/pch_pic.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kvm/intc/pch_pic.c`
- Emulates the Loongson PCH PIC and routes legacy line interrupts or MSI-expanded vectors onward to EIOINTC/DMSINTC.
- Interrupt state is tracked with `irr`, `isr`, `mask`, `edge`, `polarity`, `htmsi_en`, `route_entry[]`, and `htmsi_vector[]`; `pch_pic_update_irq()` decides when a line becomes active and forwards to `eiointc_set_irq()`.
- `pch_msi_set_irq()` chooses DMSINTC delivery when the platform exposes message interrupts and the MSI address falls in the configured DMSINTC window; otherwise it forwards MSI data as an EIOINTC vector.
- `kvm_pch_pic_read/write()` expose MMIO register behavior; attrs support initialization and direct register migration access.
- Study note: only a subset of hardware behavior is modeled; comments explicitly say auto control and route-entry handling are mostly fixed/defaulted.
