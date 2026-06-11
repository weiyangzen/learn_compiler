# Research: sources/bpf-next/arch/powerpc/kernel/cpu_setup_power.c

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/cpu_setup_power.c`
- Purpose: C reimplementation of POWER7/8/9/10/11 low-level setup and restore logic.
- Important symbols: helpers `init_hvmode_206()`, `init_LPCR_ISA206/ISA300()`, `init_FSCR*()`, `init_HFSCR()`, `init_PMU*()`, `init_DEXCR()`, plus per-generation entry points `__setup_cpu_power*()` and `__restore_cpu_power*()`.
- Dependencies: raw SPR accessors (`mfspr/mtspr/mfmsr`), CPU feature flags in `struct cpu_spec`, and register constants from `asm/reg.h`.
- Integration role: establishes host-visible privileged state for newer POWER chips: LPID/PID/AMOR/PCR/LPCR, FSCR/HFSCR, PMU controls, POWER10 DEXCR/HASHKEYR, and HVMODE feature masking when MSR_HV is absent.
- Risks/study notes: runtime feature stripping is important (`CPU_FTR_HVMODE`, `CPU_FTR_P9_TM_HV_ASSIST`); POWER11 currently reuses POWER10 setup, so generation-specific deltas must be tracked elsewhere.
