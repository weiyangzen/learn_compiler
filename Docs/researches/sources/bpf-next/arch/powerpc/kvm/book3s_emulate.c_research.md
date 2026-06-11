# Research: sources/bpf-next/arch/powerpc/kvm/book3s_emulate.c

Source group: `group-000828-86613d0591ab`
Grouped report: `Docs/researches/groups/group-000828-86613d0591ab_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_emulate.c`
Contains Book3S instruction/SPR emulation used primarily for PR-style virtualization: privileged op emulation, BAT register handling, transactional-memory corner cases, and alignment-fault helpers.

- Important symbols/configuration:
  - Opcode/XOP constants drive the decoder in `kvmppc_core_emulate_op_pr()`.
  - `spr_allowed()` enforces privilege policy, with extra restrictions for PAPR VMs and problem-state guests.
  - `kvmppc_core_emulate_op_pr()` handles `rfi[d]`, `mf/msr`, segment-register ops, TLB invalidations, SLB operations, fake `sc 1`, `dcbz`, and TM instructions under `CONFIG_PPC_TRANSACTIONAL_MEM`.
  - `kvmppc_core_emulate_mtspr_pr()` / `_mfspr_pr()` virtualize a large SPR subset, including BATs, HIDs, GQRs, FSCR/BESCR/EBB, and TM SPRs.
  - `kvmppc_set_bat()` and `kvmppc_find_bat()` manage BAT decode/storage.
- Dependencies:
  - vCPU MMU callback table (`vcpu->arch.mmu.*`), Book3S register helpers, transactional-memory host helpers, and paired-single emulation fallback.
- Integration role:
  - This is the software fallback path when a guest traps on privileged instructions in PR mode or when certain hardware features must be virtualized in software.
- Risks:
  - Many paths depend on exact MSR/TM state transitions; TM emulation is especially stateful.
  - Invalid SPR access handling intentionally queues different program interrupts depending on SPR number class and privilege.
  - `DCBZ` emulation can synthesize storage faults instead of completing the store.
- Study notes:
  - The file is decoder-heavy; follow it by instruction class first, then SPR read/write helpers.
  - HV mode deliberately does not use this logic; see the no-op emulation stubs in `book3s_hv.c`.
