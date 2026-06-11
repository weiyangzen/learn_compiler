# Research: sources/bpf-next/arch/powerpc/platforms/44x/canyonlands.c

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/platforms/44x/canyonlands.c`
Purpose: Canyonlands board support, including OF bus population, PCI resource reassignment policy, and a USB PHY reset/mux fixup via BCSR and GPIO.
Key symbols/config: `ppc460ex_of_bus`, `ppc460ex_canyonlands_fixup()`, `BCSR_USB_EN`, machine descriptor `define_machine(canyonlands)`.
Dependencies/integration: uses OF lookup/iomap, GPIO register offsets from `44x.h`, `uic_*` IRQ setup, and `ppc4xx_reset_system`.
Risks/study notes: fixup path has manual remap/unmap/error handling and board-specific magic constants; it manipulates hardware sequencing directly, so DT compatible matching must be exact.
