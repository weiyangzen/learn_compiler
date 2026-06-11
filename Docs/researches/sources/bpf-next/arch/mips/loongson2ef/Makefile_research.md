# Research: sources/bpf-next/arch/mips/loongson2ef/Makefile

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/Makefile`
Purpose: build wiring for Loongson2EF common code and board families.

Important symbols/configuration: always adds `common/` under `CONFIG_MACH_LOONGSON2EF`; board-specific subdirs selected by `CONFIG_LEMOTE_FULOONG2E` and `CONFIG_LEMOTE_MACH2F`.

Dependencies/integration: mirrors the Kconfig machine choice.

Risks: none.

Study notes: the real platform logic in this subset is in `common/`.
