# Research: sources/bpf-next/arch/arm/mach-mvebu/Makefile

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/Makefile`
- Builds common system-controller/SoC-ID code for all MVEBU, plus Armada v7 SMP/coherency/PM code, Dove support, and Kirkwood support depending on config.
- Integration role: visible source layering matches the Kconfig split between generic MVEBU and v7-specific fabric/SMP logic.
