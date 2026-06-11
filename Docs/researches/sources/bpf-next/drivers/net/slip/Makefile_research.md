# Research: sources/bpf-next/drivers/net/slip/Makefile

Source group: `group-002704-b749fba95177`
Grouped report: `Docs/researches/groups/group-002704-b749fba95177_research.md`

## `sources/bpf-next/drivers/net/slip/Makefile`
- Purpose: Build mapping for SLIP and SLHC objects.
- Important symbols/configuration: `obj-$(CONFIG_SLIP) += slip.o` and `obj-$(CONFIG_SLHC) += slhc.o`.
- Dependencies: Directly follows the Kconfig symbols.
- Integration role: Shows `slhc.o` is reusable and separately gated from the main SLIP driver.
- Risks/study notes: The separate `SLHC` object explains why `slhc.c` exports symbols rather than staying private to `slip.o`.
