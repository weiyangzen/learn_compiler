# Research: sources/bpf-next/arch/riscv/kvm/vcpu_switch.S

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/kvm/vcpu_switch.S`
- Purpose and integration: assembly context-switch path between host and guest, plus a nested-acceleration entry path and an unprivileged-trap helper. It is the ABI-critical save/restore bridge for GPRs/CSRs and optional FPU state.
- Key symbols/config/deps/risks: macros like `SAVE_HOST_GPRS`, `SAVE_GUEST_GPRS`, and CSR swaps around `SSTATUS/STVEC/SEPC/SSCRATCH` encode the exact vCPU context layout from `asm-offsets.h`; `__kvm_riscv_nacl_switch_to` injects SBI IDs into `a6/a7` before `ecall`. Study register/CSR ordering carefully; any offset drift or incomplete save set is fatal.
