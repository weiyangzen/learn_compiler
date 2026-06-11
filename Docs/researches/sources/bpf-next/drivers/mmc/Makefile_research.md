# Research: sources/bpf-next/drivers/mmc/Makefile

Source group: `group-002313-51ef5b2dde32`
Grouped report: `Docs/researches/groups/group-002313-51ef5b2dde32_research.md`

## `sources/bpf-next/drivers/mmc/Makefile`
- Purpose: top-level Kbuild entry for the MMC subsystem.
- Important symbols/configuration: `obj-$(CONFIG_MMC) += core/` and `obj-$(subst m,y,$(CONFIG_MMC)) += host/`.
- Dependencies: standard kernel Kbuild behavior.
- Integration role: always descends into `host/` when MMC support is enabled, while `core/` follows the actual tristate value.
- Risks/study notes: the `subst m,y` pattern is easy to miss but important for understanding why host subdir processing is not tied one-to-one to the core object mode.
