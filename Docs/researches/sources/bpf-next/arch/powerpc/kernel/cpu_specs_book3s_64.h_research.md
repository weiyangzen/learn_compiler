# Research: sources/bpf-next/arch/powerpc/kernel/cpu_specs_book3s_64.h

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/cpu_specs_book3s_64.h`
- Purpose: 64-bit Book3S CPU spec table covering PPC970, POWER5-11, Cell, and PA6T.
- Important symbols/config: common user-feature macros per ISA generation, `cpu_specs[]` entries with `cpu_setup`, `cpu_restore`, `machine_check_early`, PMU info, and platform strings.
- Dependencies: setup/restore code from `cpu_setup_ppc970.S`, `cpu_setup_power.c`, `cpu_setup_pa6t.S`; feature/MMU bundles like `CPU_FTRS_POWER9` and `MMU_FTRS_POWER10`.
- Integration role: canonical source for PVR-to-capability mapping on ppc64 when not using DT CPU features; also provides the restore hooks used after sleep/real-mode transitions.
- Risks/study notes: architected-mode pseudo-PVRs are treated as first-class entries; POWER11 currently reuses POWER10 setup/restore which may hide future divergence.
