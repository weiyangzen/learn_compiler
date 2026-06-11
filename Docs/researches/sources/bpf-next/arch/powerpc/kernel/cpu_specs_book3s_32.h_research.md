# Research: sources/bpf-next/arch/powerpc/kernel/cpu_specs_book3s_32.h

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/cpu_specs_book3s_32.h`
- Purpose: large PVR table for classic 32-bit Book3S CPUs (603/604/7xx/74xx families and e300 derivatives).
- Important symbols/config: `COMMON_USER`, numerous `cpu_specs[]` entries, family-specific `cpu_setup` hooks into `cpu_setup_6xx.S`, and machine-check/platform/PMC metadata.
- Dependencies: many feature bundles (`CPU_FTRS_*`), MMU traits (`MMU_FTR_HPTE_TABLE`, `MMU_FTR_USE_HIGH_BATS`, `MMU_FTR_NEED_DTLB_SW_LRU`), and optional `CONFIG_PPC_BOOK3S_603/604`, `CONFIG_PPC_83xx`.
- Integration role: central mapping from PVR to runtime feature model for 32-bit desktop/embedded Book3S chips.
- Risks/study notes: ordering is critical because several masks overlap broadly; some entries encode errata-driven feature suppression (eg specific 750FX/7450 revisions) rather than pure architectural identity.
