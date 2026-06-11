# Research: sources/bpf-next/drivers/gpio/gpio-mt7621.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-mt7621.c`
- Purpose: Mediatek MT7621 GPIO driver exposing three 32-bit banks, each as a separate generic GPIO chip with optional shared parent IRQ handling.
- Important symbols/configuration: banked register layout with per-bank stride; per-bank trigger caches `rising/falling/hlevel/llevel`; custom OF xlate maps global GPIO numbers to per-bank chips.
- Dependencies/integration: built-in OF platform driver; each bank is initialized via `gpio_generic_chip_init()`; the same parent IRQ line is requested as shared for each bank.
- Risks/study notes: trigger programming is deferred until IRQ unmask, using cached masks; `mediatek_gpio_irq_type()` clears cached trigger bits then only handles recognized sense types, so unsupported types fall through and return success with no trigger re-enabled in visible code.
