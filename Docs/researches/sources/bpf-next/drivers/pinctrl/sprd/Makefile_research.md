# Research: sources/bpf-next/drivers/pinctrl/sprd/Makefile

Source group: `group-003059-502c3b2678d1`
Grouped report: `Docs/researches/groups/group-003059-502c3b2678d1_research.md`

## `sources/bpf-next/drivers/pinctrl/sprd/Makefile`
- Purpose: Build glue for Spreadtrum pinctrl objects.
- Important symbols/config: `obj-$(CONFIG_PINCTRL_SPRD)` builds the common core object `pinctrl-sprd.o`; `obj-$(CONFIG_PINCTRL_SPRD_SC9860)` adds the SoC-specific `pinctrl-sprd-sc9860.o`.
- Dependencies/integration: Directly mirrors the Kconfig symbols in the same directory.
- Risks/study notes: No conditional composition beyond the two config symbols; useful as the quickest map from Kconfig enablement to compiled objects.
