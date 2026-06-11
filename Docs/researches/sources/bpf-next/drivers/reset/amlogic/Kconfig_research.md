# Research: sources/bpf-next/drivers/reset/amlogic/Kconfig

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/amlogic/Kconfig`
Purpose: Amlogic-specific reset-driver configuration.

Important symbols/configuration: `RESET_MESON_COMMON` is an internal tristate helper exporting shared logic via `REGMAP`; `RESET_MESON` is the main MMIO controller; `RESET_MESON_AUX` is an auxiliary-bus variant; `RESET_MESON_AUDIO_ARB` handles a separate audio memory-arbiter reset block.

Dependencies/integration: `RESET_MESON` selects `REGMAP_MMIO` and the common core; `RESET_MESON_AUX` selects `AUXILIARY_BUS` plus the common core. The split matches the source layout.

Risks/study notes: The common helper being its own symbol means symbol/export namespace handling matters; auxiliary users can be built independently from the platform driver.
