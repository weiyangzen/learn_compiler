# Research: sources/bpf-next/arch/powerpc/kernel/cpu_setup_e500.S

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/cpu_setup_e500.S`
- Purpose: low-level setup/reset/cache-flush code for Freescale/NXP e500/e500mc/e5500/e6500 Book-E cores.
- Important symbols: cache helpers `__e500_icache_setup`, `__e500_dcache_setup`, idle tuning `setup_pw20_idle`/`setup_altivec_idle`, CPU setup/restore entry points, and teardown flush routines `cpu_down_flush_*`.
- Dependencies: SPRN_L1CSR*/PWRMGTCR0/MMUCFG/HID*, IVOR setup helpers (`__setup_e500_ivors`, `__setup_ehv_ivors`, etc.), `CPU_SPEC_FEATURES` offsets, and SoC ID checks (`SVR_P2040`) for L2 presence.
- Integration role: enables L1 caches, installs interrupt-vector offsets, conditionally enables E.HV support based on `MMUCFG[LPIDSIZE]`, and supplies CPU-down flush behavior used in hotplug/power management.
- Risks/study notes: 32-bit and 64-bit paths diverge substantially; some helpers mutate advertised CPU features at runtime when hardware lacks E.HV despite the generic spec advertising it.
