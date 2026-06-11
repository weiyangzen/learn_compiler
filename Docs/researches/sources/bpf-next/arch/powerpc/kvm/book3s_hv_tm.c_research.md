# Research: sources/bpf-next/arch/powerpc/kvm/book3s_hv_tm.c

Source group: `group-000830-7a5e12d9ff3d`
Grouped report: `Docs/researches/groups/group-000830-7a5e12d9ff3d_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_tm.c`
- Purpose: POWER9 TM softpatch emulation after a host interrupt captured a TM-related guest instruction into `vcpu->arch.emul_inst`.
- Important symbols/config: `emulate_tx_failure()` reconstructs `TEXASR/TFIAR`; `kvmhv_p9_tm_emulation()` handles `RFID`, `RFEBB`, `MTMSRD`, `TSR`, `TRECLAIM`, and `TRECHKPT`. It rewinds `nip` first because softpatch delivers the next-IP.
- Dependencies/integration: consumes and mutates Book3S vcpu TM state (`shregs.msr`, `texasr`, `tfiar`, `hfscr`, `fscr`, checkpoint helpers) and returns either `RESUME_GUEST` or `-1` to force host interrupt-handler reentry.
- Risks: correctness depends on subtle MSR/TM state transitions and on matching ISA oddities such as “ignore bit 31” invalid forms. Facility-unavailable paths deliberately split between host-level H_FAC_UNAVAIL and guest-visible FAC_UNAVAIL.
- Study notes: compare each case against the corresponding architectural state transition: suspended->transactional (`RFID`, `RFEBB`, `MTMSRD`, `TSR/tresume`) versus transactional/suspended->nontransactional (`TRECLAIM`, `TRECHKPT`).
