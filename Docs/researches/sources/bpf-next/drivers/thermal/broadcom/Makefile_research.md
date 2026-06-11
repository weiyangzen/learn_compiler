# Research: sources/bpf-next/drivers/thermal/broadcom/Makefile

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/thermal/broadcom/Makefile`
- Purpose: build glue for Broadcom thermal drivers.
- Important symbols/config: one object per config symbol, mapping directly to `bcm2711_thermal.o`, `bcm2835_thermal.o`, `brcmstb_thermal.o`, `ns-thermal.o`, `sr-thermal.o`.
- Dependencies/integration: mirrors the Kconfig entries one-to-one.
- Risks/study notes: no shared local library object, so each driver is independent and pulls common helpers only from parent thermal headers.
