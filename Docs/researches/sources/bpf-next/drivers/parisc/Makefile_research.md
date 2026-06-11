# Research: sources/bpf-next/drivers/parisc/Makefile

Source group: `group-002942-83378366cc42`
Grouped report: `Docs/researches/groups/group-002942-83378366cc42_research.md`

## `sources/bpf-next/drivers/parisc/Makefile`
- Purpose: object list and build ordering for PA-RISC bus/platform drivers.
- Important symbols/config: `obj-$(CONFIG_...)` lines map Kconfig symbols to concrete objects; `obj-y += power.o` is unconditional. Comments document ordering constraints: `ccio` before subdevices, `gsc` before `lasi`/`wax`, `EISA` before `PCI`.
- Dependencies: ordering is used as a build-time proxy for init-time assumptions and IRQ/resource region ownership.
- Integration role: it ties the Kconfig surface to runtime infrastructure, ensuring core bus/IOMMU pieces are linked before dependent adapters.
- Risks: order-sensitive comments mean reordering can create subtle boot/resource regressions even if compilation still succeeds.
- Study notes: useful as the high-level dependency index for the PA-RISC side of this manifest.
