# Research: sources/bpf-next/drivers/gpio/gpio-uniphier.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-uniphier.c`
- Purpose: Socionext UniPhier GPIO driver with banked MMIO GPIO, separate hierarchical IRQ domain, and suspend/resume state save.
- Important symbols/config: bank/register translation helpers, IRQ control registers at `0x90`-`0x9c`, custom IRQ-domain ops using `socionext,interrupt-ranges`, both-edge IRQ support via IRQ mode plus filter enable.
- Dependencies/integration: parent IRQ domain discovered from OF, generic request/free, PM sleep ops, DT property `ngpios`.
- Risks/study notes: only offsets at or above `UNIPHIER_GPIO_IRQ_OFFSET` can map to IRQs; both-edge detection depends on the shared controller-wide noise filter, so debounce-like behavior is not per-pin configurable.
