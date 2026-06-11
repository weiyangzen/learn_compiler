# Research: sources/bpf-next/drivers/pinctrl/realtek/Makefile

Source group: `group-003035-af505b1c03a5`
Grouped report: `Docs/researches/groups/group-003035-af505b1c03a5_research.md`

## `sources/bpf-next/drivers/pinctrl/realtek/Makefile`
Purpose: Object build map for the Realtek DHC pinctrl drivers.

Important symbols/configuration:
- `pinctrl-rtd.o` is the common core behind all variants.
- Each per-SoC object is independently controlled by its corresponding `CONFIG_PINCTRL_RTD*` symbol.

Dependencies/integration:
- The layout matches `Kconfig`: one shared implementation file and separate SoC descriptor/provider files.

Risks:
- None visible beyond the normal requirement that Kconfig symbols and object names stay in sync.

Study notes:
- This file confirms the expected compilation unit split: reusable engine in `pinctrl-rtd.c`, SoC tables elsewhere.
