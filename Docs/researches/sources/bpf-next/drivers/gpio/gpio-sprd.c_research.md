# Research: sources/bpf-next/drivers/gpio/gpio-sprd.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-sprd.c`
- Purpose: Spreadtrum GPIO controller for 256 lines arranged as 16 banks of 16, with chained IRQ handling and per-line edge/level configuration.
- Important symbols/config: bank helpers `sprd_gpio_bank_base()` and `SPRD_GPIO_BIT()`, request/free via `SPRD_GPIO_DMSK`, input enable via `SPRD_GPIO_INEN`, IRQ programming across `IS/IBE/IEV/IE/IC/MIS`.
- Dependencies/integration: single platform device with one MMIO region and one parent IRQ, direct `gpio_chip` instead of generic-chip.
- Risks: `get()` reads `SPRD_GPIO_DATA`, so input semantics depend on hardware behavior rather than a dedicated input register; no `get_direction()` callback; handler scans every bank on each interrupt.
- Study notes: `direction_input()` both clears `DIR` and sets `INEN`; IRQ type setter also switches between edge and level flow handlers.
