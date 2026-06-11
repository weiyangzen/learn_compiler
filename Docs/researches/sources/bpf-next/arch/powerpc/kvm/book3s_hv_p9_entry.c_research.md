# Research: sources/bpf-next/arch/powerpc/kvm/book3s_hv_p9_entry.c

Source group: `group-000829-6baefab7be3b`
Grouped report: `Docs/researches/groups/group-000829-6baefab7be3b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_p9_entry.c`
- Purpose: POWER9 guest entry/exit engine: loads guest SPR/FP/VR state, switches MMU/TB/PMU context, enters guest, harvests trap state, then restores host context.
- Important symbols/configuration: `load_vcpu_state()/store_vcpu_state()` handle SPRs plus TM/FP/VR; `kvmhv_vcpu_entry_p9()` is the full entry/exit path; optional timing hooks use `CONFIG_KVM_BOOK3S_HV_P9_TIMING`.
- Dependencies: CPU feature checks (TM, Altivec, DAWR, radix prefetch bug, copy-paste abort), `local_paca`, nested guest info, LPCR/PID/LPID/TB SPRs, PMU helpers, and MMU switch helpers in the same file.
- Integration role: this is the central runtime path tying together host-save assembly, guest state from `book3s_hv.h`, PMU code from `book3s_hv_p9_perf.c`, nested state, TLB-flush requests, and RAS/HMI handlers.
- Risks: extremely order-sensitive. TB offset application/unapplication, `in_guest` critical section boundaries, MSR/RI/MMU transitions, PMU switches, and trap-specific early returns must stay consistent to avoid unrecoverable host corruption. Several workarounds are CPU-bug specific.
- Study notes: read in phases: host snapshot, guest load, MMU switch, guest run, trap decode, host restore. The comments around `MSR[RI]`, HDSISR canary, and TB offset explain most non-obvious sequencing.
