# Research: sources/bpf-next/drivers/pmdomain/amlogic/Makefile

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/pmdomain/amlogic/Makefile`
Purpose: Kbuild mapping for the Amlogic PM-domain drivers. Important symbols/configuration: `meson-ee-pwrc.o` and `meson-secure-pwrc.o` keyed by their respective config symbols. Dependencies: Kconfig selections. Integration role: straightforward build hookup for the two driver implementations. Risks: none. Study notes: no shared helper object here; each driver is self-contained.
