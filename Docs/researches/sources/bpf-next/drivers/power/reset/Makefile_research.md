# Research: sources/bpf-next/drivers/power/reset/Makefile

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/Makefile`
Purpose: object mapping for reset/poweroff drivers.

Important symbols/config: one `obj-$(CONFIG_...) += file.o` per driver; `obj-$(CONFIG_REBOOT_MODE) += reboot-mode.o` makes the reboot-mode core shared by `syscon-reboot-mode.o` and `nvmem-reboot-mode.o`.

Dependencies/integration: directly mirrors `reset/Kconfig`.

Risks/study notes: useful as an index of which drivers are legacy one-offs versus shared infrastructure users.
