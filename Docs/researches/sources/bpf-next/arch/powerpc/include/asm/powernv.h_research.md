# Research: sources/bpf-next/arch/powerpc/include/asm/powernv.h

Source group: `group-000815-9a6350878ba7`
Grouped report: `Docs/researches/groups/group-000815-9a6350878ba7_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/powernv.h`
Purpose: small PowerNV-only hook header.

Important symbols/configuration: gated by `CONFIG_PPC_POWERNV`; exports `powernv_set_nmmu_ptcr()`, `pnv_program_cpu_hotplug_lpcr()`, and `pnv_tm_init()`, with no-op stubs when disabled.

Dependencies: PowerNV platform code and callers needing NMMU/TM/hotplug setup.

Integration role: keeps call sites simple by providing build-time stubs for non-PowerNV builds.

Risks: only two functions get stubs; `pnv_program_cpu_hotplug_lpcr()` has no disabled-build declaration, so it must only be referenced under matching config elsewhere.

Study notes: `set_nmmu_ptcr` ties directly to nested MMU support hinted elsewhere in `prom.h` option vectors.
