# Research: sources/bpf-next/drivers/mtd/nand/raw/brcmnand/brcmstb_nand.c

Source group: `group-002336-5e09ee3015fa`
Grouped report: `Docs/researches/groups/group-002336-5e09ee3015fa_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/brcmnand/brcmstb_nand.c`
- Purpose: minimal STB-platform wrapper for the generic BRCMNAND controller.
- Important flow: OF match `"brcm,brcmnand"`; `probe()` just calls `brcmnand_probe(pdev, NULL)` and uses generic remove/PM hooks.
- Integration role: default glue when no SoC-specific transport/interrupt adaptation is needed.
- Study notes: all substantive behavior lives in `brcmnand.c`.
