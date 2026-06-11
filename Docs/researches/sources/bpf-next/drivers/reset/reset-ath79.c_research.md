# Research: sources/bpf-next/drivers/reset/reset-ath79.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-ath79.c`
Purpose: AR71xx/ATH79 simple MMIO reset controller with reboot integration.

Important symbols/configuration: One 32-bit register represents 32 reset lines; `FULL_CHIP_RESET` is line 24 and is asserted from a registered restart handler.

Dependencies/integration: Platform driver maps one resource, registers a devm reset controller, then registers a restart handler.

Risks/study notes: No custom xlate means the framework default 1-cell indexing applies. The restart path reuses the same assert helper as normal consumers, making line 24 a platform-critical reserved reset in practice.
