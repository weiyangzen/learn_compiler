# Research: sources/bpf-next/drivers/soc/bcm/brcmstb/Makefile

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/bcm/brcmstb/Makefile`
- Purpose: Kbuild object list for Broadcom STB common code and optional PM support.
- Important symbols/configuration: always builds `common.o` and `biuctrl.o`; conditionally includes `pm/` when `CONFIG_BRCMSTB_PM` is enabled.
- Integration role: final build wiring for the visible Broadcom STB subtree.
- Risks/study notes: `common.o` and `biuctrl.o` are referenced here but not included in the prompt, so their behavior should not be inferred beyond their existence.
