# Research: sources/bpf-next/drivers/power/reset/ocelot-reset.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/ocelot-reset.c`
Purpose: restart handler for Microsemi/Microchip switch SoCs.

Important symbols/config: match data selects syscon compatible, reset-protect register/bit, and optional serial-interface owner bit; handler clears vcore-protect, optionally forces boot SI ownership back to SIBM, then writes `SOFT_CHIP_RST`.

Dependencies/integration: reset register MMIO plus syscon regmap lookup by compatible string.

Risks/study notes: no error checks on the MMIO reset write; per-SoC boot-owner handling is encoded in static tables and is easy to misread without the hardware docs.
