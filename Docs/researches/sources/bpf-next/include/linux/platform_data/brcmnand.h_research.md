# Research: sources/bpf-next/include/linux/platform_data/brcmnand.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/platform_data/brcmnand.h`
Platform-data header for Broadcom NAND controllers. `brcmnand_platform_data` describes chip-select, partition probe types, and ECC step/strength preferences. Integration risk is direct: ECC parameters define on-flash compatibility expectations, so mismatches can make existing data unreadable.
