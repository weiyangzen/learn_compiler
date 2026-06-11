# Research: sources/bpf-next/drivers/net/ethernet/seeq/Makefile

Source group: `group-002635-538f91e4b750`
Grouped report: `Docs/researches/groups/group-002635-538f91e4b750_research.md`

## `sources/bpf-next/drivers/net/ethernet/seeq/Makefile`
Purpose: build mapping for SEEQ drivers.

- Important symbols/config: `obj-$(CONFIG_ARM_ETHER3) += ether3.o` and `obj-$(CONFIG_SGISEEQ) += sgiseeq.o`.
- Dependencies: Kconfig symbols from the same directory.
- Integration role: minimal glue from config choice to object inclusion.
- Risks/study notes: no conditional substructure or composite objects here.
