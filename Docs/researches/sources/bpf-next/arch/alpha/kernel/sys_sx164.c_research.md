# Research: sources/bpf-next/arch/alpha/kernel/sys_sx164.c

Source group: `group-000679-ca5b02064dc2`
Grouped report: `Docs/researches/groups/group-000679-ca5b02064dc2_research.md`

## `sources/bpf-next/arch/alpha/kernel/sys_sx164.c`
- SX164 platform code: Pyxis/SRM IRQ setup, PCI slot routing, Super I/O init, and a PALcode workaround enabling PCA56 motion-video instructions.
- Important symbols: `sx164_init_irq`, `sx164_map_irq`, `sx164_init_pci`, `sx164_init_arch`, vector `sx164_mv`.
- Dependencies/integration: uses Pyxis/CIA helpers, `SMC669_Init(0)`, SRM interrupt init paths, `amask(AMASK_MAX)` and inline PAL/privileged instructions to patch CPU state on old SRM PALcode.
- Risks/study notes: `sx164_init_arch` is the unusual part here, reaching into PAL-reserved instruction flow based on `pal_revision`; IRQ setup differs depending on SRM vs non-SRM by using `init_srm_irqs` or `init_pyxis_irqs`; routing table is simple but tied to exact slot numbering (`J15/J17/J18/J19` comments).
