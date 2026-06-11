# Research: sources/bpf-next/arch/arm/mach-mediatek/Kconfig

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mediatek/Kconfig`
- Declares `ARCH_MEDIATEK` and individual ARMv7 SoC switches for MT27xx/65xx/76xx/81xx families, selecting GIC, timer, pinctrl, and in some cases arch timer support.
- Study note: suboptions default to `ARCH_MEDIATEK`, so enabling the family exposes multiple SoC compatibles unless trimmed manually.
