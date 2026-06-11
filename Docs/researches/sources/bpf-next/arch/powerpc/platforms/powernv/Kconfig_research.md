# Research: sources/bpf-next/arch/powerpc/platforms/powernv/Kconfig

Source group: `group-000846-0371127538d5`
Grouped report: `Docs/researches/groups/group-000846-0371127538d5_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/Kconfig`
- Purpose: Defines PowerNV platform configuration knobs and selects its required infrastructure.
- Important symbols/config: `PPC_POWERNV` enables the platform and force-selects major subsystems like XICS/XIVE, native ICP, SMP, indirect PIO, CPU frequency, doorbells, MSI, and Radix TLB broadcast support; optional features include `OPAL_PRD`, `PPC_MEMTRACE`, and `SCOM_DEBUGFS`.
- Dependencies/integration: `PPC_POWERNV` requires `PPC64 && PPC_BOOK3S`; `PPC_MEMTRACE` further depends on `MEMORY_HOTPLUG && CONTIG_ALLOC`; `SCOM_DEBUGFS` depends on `DEBUG_FS`.
- Risks/study notes: many selects are architectural commitments rather than optional niceties, so enabling PowerNV pulls in a broad execution model. This file is the quickest map of platform-wide feature surface.
