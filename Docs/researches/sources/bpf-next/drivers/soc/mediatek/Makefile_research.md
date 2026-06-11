# Research: sources/bpf-next/drivers/soc/mediatek/Makefile

Source group: `group-003289-147066e38e74`
Grouped report: `Docs/researches/groups/group-003289-147066e38e74_research.md`

## `sources/bpf-next/drivers/soc/mediatek/Makefile`
Purpose: maps Kconfig symbols to object files.

Important symbols/config:
- One object per feature for most drivers, e.g. `CONFIG_MTK_CMDQ -> mtk-cmdq-helper.o`.
- `CONFIG_MTK_MMSYS` builds both `mtk-mmsys.o` and `mtk-mutex.o`, showing mutex support is treated as part of the multimedia subsystem feature.
- `CONFIG_MTK_SOCINFO` and `CONFIG_MTK_REGULATOR_COUPLER` are built as standalone units.

Dependencies/integration:
- Build-time glue between `Kconfig` and implementation files.
- Confirms that the SoC-specific `*-mmsys.h` headers are private data-only helpers, not separate compilation units.

Risks/study notes:
- `mtk-mutex.o` being tied to `CONFIG_MTK_MMSYS` means consumers must enable MMSYS even if they mainly need display mutex support.
- No per-SoC object split: SoC variation is table-driven inside shared C files.
