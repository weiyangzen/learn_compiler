# Research: sources/bpf-next/arch/powerpc/include/asm/dbell.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/dbell.h`
Purpose: doorbell/message-send support for inter-CPU/IPI signaling, including Book3S HV vs guest instruction selection. It provides low-level message composition and SMP helpers.
Key symbols/config: `enum ppc_dbell`, `PPC_DBELL_*` bit builders, `_ppc_msgsnd`, `ppc_msgsync`, `_ppc_msgclr`, `doorbell_{global,core}_ipi()`, `doorbell_try_core_ipi()`. Depends on thread topology, feature fixups, and KVM host-IPI bookkeeping.
Integration/risk/study: Instruction choice depends on `CPU_FTR_HVMODE` and platform type. Ordering is explicit: `ppc_msgsnd_sync()` acts as the pre-send barrier; misuse could create lost or stale IPI semantics.
