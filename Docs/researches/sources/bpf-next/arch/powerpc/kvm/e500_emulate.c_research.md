# Research: sources/bpf-next/arch/powerpc/kvm/e500_emulate.c

Source group: `group-000832-22cbe89061ed`
Grouped report: `Docs/researches/groups/group-000832-22cbe89061ed_research.md`

## `sources/bpf-next/arch/powerpc/kvm/e500_emulate.c`
- Purpose: e500-specific instruction and SPR emulation on top of generic BookE emulation, especially TLB operations, message send/clear, cache-lock instruction behavior, timer config exposure, and implementation-specific SPRs.
- Important symbols/config: opcode constants like `XOP_TLBWE`, `XOP_TLBSX`, `XOP_EHPRIV`; `kvmppc_core_emulate_op_e500()` dispatches instruction emulation; `kvmppc_core_emulate_mtspr_e500()`/`mfspr` virtualize MAS, PID, L1CSR, HID, MMUCFG/EPTCFG-related state. `CONFIG_KVM_E500MC`, `CONFIG_KVM_BOOKE_HV`, `CONFIG_SPE_POSSIBLE`, and `CONFIG_ALTIVEC` change exposed behavior.
- Dependencies: delegates TLB instruction semantics to `e500_mmu.c` and falls back to `kvmppc_booke_emulate_*`.
- Integration role: this file is the e500 ISA personality layer used by both e500 PR and e500mc/HV-style backends.
- Risks: correctness depends on keeping shared MAS state and per-vCPU side storage coherent. `kvmppc_e500_emul_msgsnd()` uses `dbell2prio(rb)` instead of `param`, which stands out as a potential bug or at least a detail worth verifying.
- Study notes: map each emulated SPR to whether it lives in `vcpu->arch.shared`, `struct kvmppc_vcpu_e500`, or generic `vcpu->arch`.
