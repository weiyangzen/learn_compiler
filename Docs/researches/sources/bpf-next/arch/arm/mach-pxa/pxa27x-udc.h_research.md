# Research: sources/bpf-next/arch/arm/mach-pxa/pxa27x-udc.h

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/pxa27x-udc.h`
Purpose: register/bitfield definition header for the PXA27x USB Device Controller. Key symbols/config: `UDCCR`, `UDCICR*`, `UDCISR*`, `UDCCSR*`, endpoint byte-count/data/config registers, `UP2OCR/UP3OCR`, and many endpoint control bit masks. Dependencies/integration: low-level UDC driver code can use these macros against the fixed MMIO mapping from `pxa-regs.h`. Risks/study notes: this header is effectively hardware ABI documentation; duplicate defines like `UDC_INT_FIFOERROR` and `UDC_INT_PACKETCMP` appear twice.
