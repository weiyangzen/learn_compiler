# Research: sources/bpf-next/include/dt-bindings/clock/mediatek,mtmips-sysc.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mediatek,mtmips-sysc.h`
Purpose: compact binding header for older Ralink/MediaTek MIPS SoCs, with separate clock ID lists per chip family (`RT2880`, `RT305X`, `RT3352`, `RT3883`, `RT5350`, `MT7620`, `MT76X8`). Important symbols are per-family flat IDs like `RT305X_CLK_I2S` or `MT7620_CLK_PLL`.
Dependencies/integration: used by per-SoC sysc/clock drivers where each family exposes a different clock inventory. Risks/study notes: IDs restart from zero for each family, so consumers must pair the right header constants with the right compatible; similar peripheral names exist across families but the presence/ordering differs.
