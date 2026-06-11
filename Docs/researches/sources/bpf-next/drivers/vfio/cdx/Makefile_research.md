# Research: sources/bpf-next/drivers/vfio/cdx/Makefile

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/cdx/Makefile`
- Purpose: builds the CDX VFIO driver and conditionally its MSI interrupt support.
- Important symbols/config: `vfio-cdx-objs := main.o`; `intr.o` only when `CONFIG_GENERIC_MSI_IRQ`.
- Dependencies/integration: separates generic VFIO/CDX device plumbing from optional interrupt implementation.
- Risks: IRQ ioctls degrade to stubs when generic MSI IRQ support is absent.
- Study notes: pair with `private.h` to see how the no-`CONFIG_GENERIC_MSI_IRQ` fallback works.
