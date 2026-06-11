# Research: sources/bpf-next/arch/arm/mach-meson/Kconfig

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-meson/Kconfig`
- Declares `ARCH_MESON` with Meson6 and Meson8 family options, selecting GPIO, generic irq chip, GIC, timer, L2X0, pinctrl, and SMP support blocks.
- Study note: Meson8 also selects common clock and GPIO IRQ support, so feature split is partly SoC-generation specific.
