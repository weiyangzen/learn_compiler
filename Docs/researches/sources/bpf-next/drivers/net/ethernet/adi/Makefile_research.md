# Research: sources/bpf-next/drivers/net/ethernet/adi/Makefile

Source group: `group-002381-fa7a03f14b22`
Grouped report: `Docs/researches/groups/group-002381-fa7a03f14b22_research.md`

## `sources/bpf-next/drivers/net/ethernet/adi/Makefile`
- Purpose: build glue for the ADI Ethernet directory.
- Important symbols/config: `obj-$(CONFIG_ADIN1110) += adin1110.o` compiles the full driver into the kernel or as a module based on Kconfig.
- Dependencies/integration: directly maps `CONFIG_ADIN1110` from `Kconfig` to the implementation file.
- Risks/study notes: no composite objects or helper objects are split out, so all ADIN1110/ADIN2111 logic lives in a single translation unit.
