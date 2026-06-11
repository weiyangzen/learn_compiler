# Research: sources/bpf-next/arch/powerpc/kvm/tm.S

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/kvm/tm.S`
Low-level transactional-memory save/restore for KVM guests, built only with `CONFIG_PPC_TRANSACTIONAL_MEM`. Core routines are `__kvmppc_save_tm` and `__kvmppc_restore_tm`, with PR-KVM C-callable wrappers `_kvmppc_save_tm_pr` / `_kvmppc_restore_tm_pr`; they snapshot GPRs, CR/XER/LR/CTR/TAR/AMR/PPR/DSCR, TEXASR/TFHAR/TFIAR, and FP/VR state into `vcpu` save areas. This file is integration-critical with PACA/HSTATE scratch storage, TM instructions (`TRECLAIM`, `TRECHKPT`), and MSR bit choreography; ordering around RI, stack recovery, and SPR restore is the main correctness risk.
