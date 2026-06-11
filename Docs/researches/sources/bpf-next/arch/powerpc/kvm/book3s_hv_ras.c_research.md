# Research: sources/bpf-next/arch/powerpc/kvm/book3s_hv_ras.c

Source group: `group-000829-6baefab7be3b`
Grouped report: `Docs/researches/groups/group-000829-6baefab7be3b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_ras.c`
- Purpose: reliability/availability/serviceability helpers for guest machine checks and HMIs, including pre-POWER9 subcore TB resync coordination and POWER9 TB-offset-aware HMI handling.
- Important symbols: `kvmppc_realmode_machine_check()` captures and annotates `machine_check_event`; `kvmppc_p9_realmode_hmi_handler()` temporarily removes/reapplies TB offset around OPAL HMI handling; pre-P9 `kvmppc_realmode_hmi_handler()` coordinates `in_guest[]` and TB resync leadership across subcores.
- Dependencies: OPAL/HMI hooks, `local_paca`, per-vcore TB offset bookkeeping, SLB/TLB flush helpers, and machine-check event APIs.
- Integration role: invoked from the guest exit path when traps indicate MCE/HMI, translating low-level hardware recovery into KVM-visible state and preserving guest/host TB invariants.
- Risks: HMI/TB comments make clear this area is architecture-fragile. Mismanaging `tb_offset_applied` or subcore coordination can leave host and guest TB domains mixed. Recovery classification for POWER7 MC paths is intentionally conservative.
- Study notes: POWER9 and pre-POWER9 flows are substantially different; do not generalize the subcore logic to P9+.
