# Research: sources/bpf-next/drivers/net/ethernet/broadcom/genet/Makefile

Source group: `group-002417-e47b337d3a2f`
Grouped report: `Docs/researches/groups/group-002417-e47b337d3a2f_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/genet/Makefile`
Purpose: Kbuild fragment for the Broadcom GENET Ethernet driver.

Important symbols/configuration:
- `obj-$(CONFIG_BCMGENET) += genet.o`
- `genet-objs := bcmgenet.o bcmmii.o bcmgenet_wol.o`

Dependencies/integration role:
- The driver is built only when `CONFIG_BCMGENET` is enabled.
- The final `genet.o` is a composite object assembled from three component objects listed in `genet-objs`.
- This file is the build-system entry point connecting the GENET driver sources into the kernel.

Risks:
- Build composition is entirely declarative here; any file rename/removal must be reflected in `genet-objs`.
- Missing or mismatched Kconfig symbol wiring would exclude the driver from builds.

Study notes:
- Use this file as the module composition map: start analysis from the three listed objects in this order when studying the GENET driver subset.
