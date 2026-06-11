# Research: sources/bpf-next/arch/arm/mach-mvebu/coherency_ll.S

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/coherency_ll.S`
- Low-level assembly for enabling/disabling coherency and adding CPUs to the coherency SMP group. It can operate before the MMU is enabled by reading either `coherency_base` or `coherency_phys_base`, derives a CPU bitmask from MPIDR, and updates fabric registers with `ldrex/strex`.
- Study note: this code is explicitly written to work very early with no stack; the physical-address fallback relies on a relative literal at label `3:`.
