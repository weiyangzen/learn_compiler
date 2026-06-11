# Research: sources/bpf-next/arch/powerpc/kvm/book3s_hv_interrupts.S

Source group: `group-000829-6baefab7be3b`
Grouped report: `Docs/researches/groups/group-000829-6baefab7be3b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_interrupts.S`
- Purpose: assembly guest entry/exit stub in vmalloc/module memory plus host PMU save helper used before partition switch.
- Important symbols: `__kvmppc_vcore_entry` saves host stack/LR/NVGPRs/CR/DSCR/DABR, snapshots PMU via `kvmhv_save_host_pmu`, programs HDEC from DEC, and branches into `kvmppc_hv_entry_trampoline`; return path restores host non-volatile state and returns to C.
- Dependencies: PACA/HSTATE offsets, SPR definitions, feature fixups (`CPU_FTR_ARCH_207S`), and C trampoline/handlers elsewhere.
- Integration role: this is the first/last code around guest execution in module text, so it preserves host context the C path in `book3s_hv_p9_entry.c` assumes is intact.
- Risks: assembly save/restore layout must stay aligned with stack frame and PACA offset definitions; PMU freeze ordering and POWER8 PMAE workaround are architecture-specific and fragile.
- Study notes: `kvmhv_save_host_pmu` only stores PMU state if `PACA_PMCINUSE` is set, so later PMU restore code must tolerate “host not using PMU” cases.
