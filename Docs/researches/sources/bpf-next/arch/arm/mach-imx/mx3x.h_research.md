# Research: sources/bpf-next/arch/arm/mach-imx/mx3x.h

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-imx/mx3x.h`
- Full i.MX3x family map header. It documents virtual/physical memory layout and defines register windows for AIPS, SPBA, AVIC, memory controller blocks, chip-select regions, and a large set of fixed IRQ IDs.
- Dependencies are legacy ARM IRQ numbering (`NR_IRQS_LEGACY`) and shared mapping macros. Study note: this is the central constant catalog for MX31/MX35-era code; risks are the same as other legacy map headers, namely hard-coded addresses and interrupts with no runtime validation.
