# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/64/kexec.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/kexec.h`
Purpose: Resets privileged state (AMR/IAMR/CIABR/DEXCR/HASHKEYR) before kexec on Book3S/64.

Important symbols/configuration: Inline `reset_sprs()` gated by CPU feature bits `CPU_FTR_ARCH_206`, `CPU_FTR_ARCH_207S`, `CPU_FTR_ARCH_31`, and `CPU_FTR_HVMODE`.

Dependencies: SPR accessors and `plpar_set_ciabr()` when not in hypervisor mode.

Integration role: Sanitizes execution environment so the next kernel does not inherit stale protection/debug state.

Risks: Feature gating is essential; writing unsupported SPRs would fault. `isync()` is used as final serialization before reset path.

Study notes: Security/state-hygiene oriented, not MM-specific.
