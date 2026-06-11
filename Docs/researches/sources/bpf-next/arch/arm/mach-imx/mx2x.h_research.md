# Research: sources/bpf-next/arch/arm/mach-imx/mx2x.h

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-imx/mx2x.h`
- Shared i.MX21/i.MX27 hardware map header. It enumerates AIPI and SAHB1 peripheral base addresses, fixed legacy IRQ numbers, and DMA request IDs.
- Integration role is compile-time wiring for legacy mach code and drivers that still use hard-coded SoC constants instead of DT discovery. Risk: all IRQ and DMA mappings are fixed numeric ABI, so any mismatch against actual silicon/manuals propagates widely.
