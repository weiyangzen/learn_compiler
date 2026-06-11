# Research: sources/bpf-next/arch/sparc/kernel/pcic.c

Source group: `group-000890-4b9d8396e711`
Grouped report: `Docs/researches/groups/group-000890-4b9d8396e711_research.md`

## `sources/bpf-next/arch/sparc/kernel/pcic.c`
- Purpose: MicroSPARC-IIep PCIC host-controller driver for sun4m-class systems, including config-space access, interrupt routing, timer hookup, and NMI-based speculative access recovery.
- Important symbols: board-specific interrupt maps (`pcic_i_*`, `pcic_known_sysnames`); `pcic_read/write_config*()` perform indirect config cycles through PCIC registers; `pcic_probe()` maps PROM-described resources and selects an IRQ map by system name; `pcibios_fixup_bus()` attaches PROM cookies, rewrites I/O BARs into MMIO aliases, and assigns IRQs; `pci_time_init()` hooks the PCIC timer into SPARC clock facilities.
- Dependencies/config: uses PROM interfaces directly, `struct linux_pcic`/`linux_pbm_info`/`pcidev_cookie` from SPARC headers, custom NMI trap patching, and architecture IRQ/timer infrastructure.
- Integration role: legacy single-controller path outside the sparc64 PBM framework; provides `pcic_ops`, `pcic_build_device_irq()`, and timer/IRQ glue for IIep systems.
- Risks: interrupt routing is explicitly hardcoded because PROM data is insufficient; only bus 0 is supported; I/O BAR rewriting depends on a fixed alias window and warns that high I/O-space devices may oops.
- Study notes: speculative config reads can trap via NMI, with `pcic_nmi()` advancing `pc/npc` to skip the faulting load; `pcic_init()` disables IOTLB translation and widens DMA memory space before scanning devices.
