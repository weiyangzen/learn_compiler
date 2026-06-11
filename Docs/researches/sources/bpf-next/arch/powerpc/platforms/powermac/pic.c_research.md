# Research: sources/bpf-next/arch/powerpc/platforms/powermac/pic.c

Source group: `group-000845-33aa4380c44b`
Grouped report: `Docs/researches/groups/group-000845-33aa4380c44b_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powermac/pic.c`
- Purpose: interrupt controller support for PowerMac, covering legacy Apple PICs on PPC32 and MPIC-based Core99/G5 systems.
- Important symbols/config: PPC32 path defines `struct pmac_irq_hw`, cached/lost interrupt bitmaps, `pmac_pic` irq_chip, legacy probe `pmac_pic_probe_oldstyle()`, and PM suspend syscore hooks. MPIC path uses `pmac_setup_one_mpic()` and `pmac_pic_probe_mpic()`.
- Dependencies: OF interrupt parsing, irq domains, raw MMIO access to Apple PIC registers, MPIC framework, and PowerMac feature calls to enable MPIC blocks.
- Integration role: `setup.c` uses `pmac_pic_init()` as `init_IRQ`. The code also adjusts OF IRQ workaround flags for oldworld/newworld/BootX cases, supplies `ppc_md.get_irq`, and handles cascaded Gatwick/secondary PIC topologies.
- Risks: legacy lost-interrupt replay is manual and tied to cached masks; retrigger logic for cascaded sources is delicate. Oldworld IRQ parsing walks parent PCI nodes to work around missing properties, so OF oddities directly affect correctness.
- Study notes: there are effectively two drivers in one file. For PPC32, follow mask/ack/retrigger plus `pmac_pic_get_irq()`. For newer systems, the interesting part is detection/initialization of MPIC instances and NMI hookup.
