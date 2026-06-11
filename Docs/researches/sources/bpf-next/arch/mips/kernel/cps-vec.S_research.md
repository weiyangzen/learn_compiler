# Research: sources/bpf-next/arch/mips/kernel/cps-vec.S

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/cps-vec.S`
- Purpose: MIPS CPS core boot, exception vectors, MT/VP startup, cache init, and optional suspend helpers.
- Important symbols: `mips_cps_core_boot`, exception stubs, `mips_cps_core_init`, `mips_cps_get_bootcfg`, `mips_cps_boot_vpes`, `mips_cps_cache_init`, optional `mips_cps_pm_save/restore`.
- Dependencies/integration: ties together CM/CPC/GCR registers, EVA init, boot config structs from `asm-offsets`, MT ASE or VP support, and optional NS16550 BEV dump helpers.
- Risks/study notes: highly config- and ISA-sensitive. It mixes cluster/core/VPE topology logic with very early cache/coherency transitions, so it is a prime place for boot-order bugs.
