# Research: sources/bpf-next/drivers/net/ethernet/rdc/Kconfig

Source group: `group-002630-b89e7fa66ad1`
Grouped report: `Docs/researches/groups/group-002630-b89e7fa66ad1_research.md`

## `sources/bpf-next/drivers/net/ethernet/rdc/Kconfig`
- Purpose: Kconfig menu for RDC Ethernet drivers.
- Important symbols/config: `NET_VENDOR_RDC` gates the submenu; `R6040` is the actual driver option, `tristate`, `depends on PCI`, and selects `CRC32`, `MII`, `PHYLIB`.
- Dependencies/integration: drives build inclusion of `r6040.o` via the matching Makefile.
- Risks/study notes: no hidden tuning knobs here; enabling vendor menu alone does not build anything.
