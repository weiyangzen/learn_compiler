# Research: sources/bpf-next/arch/powerpc/kvm/book3s_hv_tm_builtin.c

Source group: `group-000830-7a5e12d9ff3d`
Grouped report: `Docs/researches/groups/group-000830-7a5e12d9ff3d_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_tm_builtin.c`
- Purpose: early TM emulation for the special case where the guest is still in real suspend state and KVM wants to get back to guest without dooming the transaction.
- Important symbols/config: `kvmhv_p9_tm_emulation_early()` handles only a subset (`RFID`, `RFEBB`, `MTMSRD`, `TSR`) and returns boolean success/fallback; `kvmhv_emulate_tm_rollback()` restores checkpointed state and sets CR0 for rollback semantics.
- Dependencies/integration: directly reads/writes live SPRs (`FSCR`, `BESCR`, `EBBRR`) plus vcpu TM state, so callers must already have established the “real suspend mode, not fake suspend” precondition.
- Risks: intentionally narrow; unsupported instructions return 0 rather than partial emulation. Because it mixes architectural state from hardware SPRs and saved vcpu state, wrong call context would mis-sync guest TM state.
- Study notes: this is the “fast safe subset” complement to `book3s_hv_tm.c`; the fallback path is the full emulation/rollback machinery.
