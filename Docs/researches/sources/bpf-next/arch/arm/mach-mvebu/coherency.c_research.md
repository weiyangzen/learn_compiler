# Research: sources/bpf-next/arch/arm/mach-mvebu/coherency.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/coherency.c`
- Coherency-fabric support for Armada 370/XP/375/380. It maps fabric registers, exposes `set_cpu_coherent()` and `coherency_available()`, mutates MMIO mapping policy on Armada 375/380 to `MT_UNCACHED`, optionally marks PL310 nodes as `arm,io-coherent`, and registers bus notifiers that set `dev->dma_coherent = true` for new platform/PCI devices.
- Dependencies: DT compatible matching, low-level assembly helpers in `coherency_ll.S`, MBUS, PCI, SMP state, and SoC-ID logic. Risks/study notes: behavior is gated by `is_smp()`, so single-core cases do not get hardware I/O coherency here; the ioremap override is architecture-wide once installed.
