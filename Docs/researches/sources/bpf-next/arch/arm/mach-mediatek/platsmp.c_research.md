# Research: sources/bpf-next/arch/arm/mach-mediatek/platsmp.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mediatek/platsmp.c`
- MediaTek SMP secondary boot support. It stores per-SoC boot metadata in `struct mtk_smp_boot_info`, selects the matching table by compatible, maps either reserved TrustZone memory or an MMIO block, writes `secondary_startup_arm` to the jump register, and wakes CPUs by writing per-core keys then sending an IPI.
- Dependencies: DT compatibles, `secondary_startup_arm`, and either `phys_to_virt()` or `ioremap()` depending on boot method. Risks/study notes: supported SoCs are table-driven and strict; boot fails if no matching entry or missing key/register mapping for a CPU.
