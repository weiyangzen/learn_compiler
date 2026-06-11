# Research: sources/bpf-next/drivers/reset/amlogic/Makefile

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/amlogic/Makefile`
Purpose: Build manifest for Amlogic reset drivers.

Important symbols/configuration: Maps `CONFIG_RESET_MESON`, `CONFIG_RESET_MESON_AUX`, `CONFIG_RESET_MESON_COMMON`, and `CONFIG_RESET_MESON_AUDIO_ARB` to their corresponding objects.

Dependencies/integration: Reflects the layered design: common core plus two front-ends and one special-purpose audio arbiter driver.

Risks/study notes: `reset-meson-common.o` must be present whenever either main or auxiliary users need exported symbols; the Kconfig `select` relationships are what enforce that.
