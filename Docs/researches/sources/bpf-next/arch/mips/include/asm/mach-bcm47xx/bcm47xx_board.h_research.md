# Research: sources/bpf-next/arch/mips/include/asm/mach-bcm47xx/bcm47xx_board.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-bcm47xx/bcm47xx_board.h`
BCM47xx board-identification vocabulary. It enumerates a large set of known boards across vendors, defines `BCM47XX_BOARD_MAX_NAME`, and declares detection/query helpers. Integration role is standardized board identity for platform quirks and naming. Study note: the enum itself is effectively a compatibility list shared by detection and board-specific behavior.
