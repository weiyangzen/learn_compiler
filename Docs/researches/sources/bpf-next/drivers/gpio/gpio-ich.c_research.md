# Research: sources/bpf-next/drivers/gpio/gpio-ich.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-ich.c`
- Purpose: Intel ICH/Avoton GPIO driver for LPC I/O-space GPIO blocks across several chipset generations.
- Important symbols/configuration: chipset behavior is described by `struct ichx_desc`; register offsets differ for classic ICH and Avoton; global singleton `ichx_priv` holds chip state, cached output levels, and resources; request/get hooks specialize ICH6/3100 quirks and GPE0-based input reads.
- Dependencies/integration: platform driver fed by `struct lpc_ich_info` platform data; uses I/O port resources rather than MMIO; registers one gpiochip with optional PM/GPE0 region access.
- Risks/study notes: singleton design means only one active instance is expected; many operations rely on BIOS-programmed `USE_SEL`; `use_outlvl_cache` compensates for hardware that cannot read back outputs; availability is group-based via `use_gpio` bitmask, not per-line discovery.
