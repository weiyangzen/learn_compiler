# Research: sources/bpf-next/include/linux/mtd/platnand.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/platnand.h`
- Purpose: platform NAND board-data definitions for older/raw NAND controller integrations.
- Key symbols: `struct platform_nand_chip`, `struct platform_nand_ctrl`, `struct platform_nand_data`.
- Dependencies/integration: bridges platform-specific probe/control/data-path callbacks into `rawnand` drivers, including partitions and BBT options. Risk/study notes: this is legacy-style glue around `nand_chip` callbacks; the split between chip-level and controller-level settings is important when reading older drivers.
