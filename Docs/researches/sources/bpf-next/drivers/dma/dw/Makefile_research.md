# Research: sources/bpf-next/drivers/dma/dw/Makefile

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw/Makefile`
- Build composition for the AHB DMAC family: `dw_dmac_core.o` from `core.o`, `dw.o`, `idma32.o`, plus optional `acpi.o`; separate front-ends for platform (`platform.o`, optional `of.o`), PCI (`pci.o`), and `rzn1-dmamux`.
- Integration role: shows that `core.o` is generic engine logic while `dw.o` and `idma32.o` provide controller-specific operations.
- Study note: useful map when tracing exported probe/remove helpers versus bus glue.
