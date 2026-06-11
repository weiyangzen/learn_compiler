# Research: sources/bpf-next/drivers/misc/ocxl/Makefile

Source group: `group-002308-daba3d22370e`
Grouped report: `Docs/researches/groups/group-002308-daba3d22370e_research.md`

## `sources/bpf-next/drivers/misc/ocxl/Makefile`
- Purpose: build composition for the OCXL driver stack.
- Important symbols: `ocxl-y` aggregates `main.o pci.o config.o file.o pasid.o mmio.o link.o context.o afu_irq.o sysfs.o trace.o core.o`; `obj-$(CONFIG_OCXL) += ocxl.o`; `CFLAGS_trace.o := -I$(src)`.
- Integration role: shows OCXL is a multi-object monolithic module with internal subcomponents rather than separate modules.
- Risks: tracepoint build path depends on special include flags; `CONFIG_PPC_WERROR` promotes warnings to errors.
- Study notes: this subset only exposes some of the listed source files, so behavior is incomplete without the remaining OCXL sources.
