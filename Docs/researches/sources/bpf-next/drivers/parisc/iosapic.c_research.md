# Research: sources/bpf-next/drivers/parisc/iosapic.c

Source group: `group-002942-83378366cc42`
Grouped report: `Docs/researches/groups/group-002942-83378366cc42_research.md`

## `sources/bpf-next/drivers/parisc/iosapic.c`
- Purpose: PA-RISC IO-SAPIC interrupt routing/management for PCI platforms, including PDC interrupt-routing-table loading, IRdT programming, IRQ allocation, and irqchip integration.
- Important symbols/config: global IRT state `irt_cell`/`irt_num_entry`; `iosapic_load_irt()` loads PAT or legacy PDC tables; `iosapic_xlate_pin()` resolves PCI device slot/pin to an IRT entry; `iosapic_fixup_irq()` allocates a CPU transaction IRQ per IO-SAPIC input and programs bookkeeping; `iosapic_mask_irq()`/`iosapic_unmask_irq()`/`iosapic_eoi_irq()` manage IRdT state.
- Dependencies: PAT/legacy PDC firmware APIs, PCI core, CPU transaction interrupt APIs, `iosapic_private.h` structures, optional `CONFIG_SUPERIO` quirks.
- Integration role: sits between PCI host bridge drivers and Linux IRQ delivery. Bridges register IO-SAPIC instances via `iosapic_register()`, then call `iosapic_fixup_irq()` during PCI IRQ assignment.
- Risks: correctness depends heavily on firmware-supplied IRT accuracy; legacy vs PAT paths differ materially; global IRT state and list management imply platform-wide singleton assumptions; naming of mask/unmask semantics looks inverted relative to IRdT enable-bit setting and deserves verification in surrounding code.
- Study notes: split it into three concerns: firmware table acquisition, slot/pin translation, and per-vector irqchip programming.
