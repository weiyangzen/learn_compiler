# Research: sources/bpf-next/drivers/soc/microchip/mpfs-mss-top-sysreg.c

Source group: `group-003290-6d674111fde8`
Grouped report: `Docs/researches/groups/group-003290-6d674111fde8_research.md`

## `sources/bpf-next/drivers/soc/microchip/mpfs-mss-top-sysreg.c`
- Purpose: MFD parent for the MPFS MSS top sysreg block.
- Important symbols: child cell list contains `"mpfs-reset"`.
- Dependencies/integration: matches `microchip,mpfs-mss-top-sysreg`, adds MFD children, then populates DT child platform devices with `devm_of_platform_populate()`.
- Risks/study notes: simple composition driver; ordering matters because child devices are added before DT subnodes are populated.
