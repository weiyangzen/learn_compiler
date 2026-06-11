# Research: sources/bpf-next/drivers/pmdomain/bcm/Makefile

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/pmdomain/bcm/Makefile`
Purpose: Kbuild mapping for Broadcom PM-domain drivers. Important symbols/configuration: objects `bcm-pmb.o`, `bcm2835-power.o`, `bcm63xx-power.o`, and `raspberrypi-power.o` behind their config symbols. Dependencies: matching Kconfig selections. Integration role: standard build hookups for the four driver families. Risks: none. Study notes: note the coexistence of both `bcm2835-power` and `raspberrypi-power`; they target different control planes.
