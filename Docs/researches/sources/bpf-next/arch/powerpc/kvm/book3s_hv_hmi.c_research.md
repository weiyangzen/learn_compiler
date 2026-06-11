# Research: sources/bpf-next/arch/powerpc/kvm/book3s_hv_hmi.c

Source group: `group-000829-6baefab7be3b`
Grouped report: `Docs/researches/groups/group-000829-6baefab7be3b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_hmi.c`
- Purpose: minimal HMI coordination helpers for pre-POWER9 split-subcore handling.
- Important symbols: `wait_for_subcore_guest_exit()` spins until all sibling subcores report `in_guest[] == 0`; `wait_for_tb_resync()` spins on `CORE_TB_RESYNC_REQ_BIT`.
- Dependencies: `local_paca->sibling_subcore_state`, `MAX_SUBCORE_PER_CORE`, and `cpu_relax()`.
- Integration role: called from RAS/HMI paths to ensure TB resync and guest exit coordination happen before OPAL or host code mutates shared timebase state.
- Risks/study notes: both functions are pure busy-waits with no timeout; correctness depends entirely on `sibling_subcore_state` being initialized and maintained elsewhere. POWER9+ intentionally bypasses this path.
