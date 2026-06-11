# Research: sources/bpf-next/arch/arm/mach-mvebu/cpu-reset.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/cpu-reset.c`
- Maps the Armada CPU-reset block and exposes `mvebu_cpu_reset_deassert()`. Init prefers the modern `"marvell,armada-370-cpu-reset"` binding but falls back to an older PMSU binding with a warning.
- Dependencies: DT resource parsing and raw MMIO. Risks/study notes: global `cpu_reset_base` is optional; callers must handle `-ENODEV`/`-EINVAL` if the block is absent or too small.
