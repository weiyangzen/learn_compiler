# Research: sources/bpf-next/arch/mips/ralink/Kconfig

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/ralink/Kconfig`
Purpose: Kconfig for Ralink/MediaTek MIPS SoCs. Key configuration: SoC choice (`SOC_RT288X`, `SOC_RT305X`, `SOC_RT3883`, `SOC_MT7620`, `SOC_MT7621`), optional `IRQ_INTC`, `RALINK_ILL_ACC`, and per-board builtin DTB selection for non-MT7621 systems. Integration role: controls which platform code, PCI support, GIC support, and DTB are compiled. Study note: MT7621 selects generic PCI drivers, unlike earlier SoCs that use local arch PCI drivers.
