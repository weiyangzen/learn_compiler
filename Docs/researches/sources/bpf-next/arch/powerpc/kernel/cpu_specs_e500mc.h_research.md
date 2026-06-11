# Research: sources/bpf-next/arch/powerpc/kernel/cpu_specs_e500mc.h

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/cpu_specs_e500mc.h`
- Purpose: CPU spec table for e500mc/e5500/e6500 families.
- Important symbols: `COMMON_USER_BOOKE`, `cpu_specs[]` entries with 32/64-bit conditional restore hooks and `cpu_down_flush` callbacks.
- Dependencies: `__setup_cpu_e500mc/e5500/e6500`, optional `__restore_cpu_e5500/e6500`, `machine_check_e500mc`, and feature/MMU bundles.
- Integration role: bridges newer Book-E parts into generic CPU identification, including Altivec exposure for e6500 and larger cache line sizes.
- Risks/study notes: `e500mc` entry is present only on PPC32; `e5500/e6500` exist in both worlds but have different restore semantics under `CONFIG_PPC32`.
