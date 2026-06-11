# Research: sources/bpf-next/drivers/parisc/gsc.c

Source group: `group-002942-83378366cc42`
Grouped report: `Docs/researches/groups/group-002942-83378366cc42_research.md`

## `sources/bpf-next/drivers/parisc/gsc.c`
- Purpose: shared interrupt infrastructure for GSC-family ASICs and related devices.
- Important symbols/config: `gsc_alloc_irq()`/`gsc_claim_irq()` allocate CPU transaction IRQs; `gsc_asic_intr()` demultiplexes ASIC-local IRR bits to Linux IRQs; `gsc_asic_mask_irq()`/`gsc_asic_unmask_irq()` manipulate IMR bits; `gsc_assign_irq()` hands out Linux IRQ numbers in the GSC range; `gsc_fixup_irqs()` walks child devices and invokes bus-specific `choose_irq()` callbacks.
- Dependencies: PA transaction IRQ allocator (`txn_*`), parisc device tree traversal, `gsc.h` register offsets and structs, generic IRQ core.
- Integration role: common substrate reused by `asp.c`, `lasi.c`, and similar ASIC drivers so each concrete chip only supplies local IRQ-numbering policy.
- Risks: `gsc_assign_irq()` uses a static incrementing IRQ number pool; `gsc_find_local_irq()` returns `NO_IRQ` on mismatch but callers often assume a valid local index; affinity reprogramming is unsupported for some hardware (`sversion != 0x70` guard).
- Study notes: this is the abstraction layer to understand before reading specific GSC ASIC drivers.
