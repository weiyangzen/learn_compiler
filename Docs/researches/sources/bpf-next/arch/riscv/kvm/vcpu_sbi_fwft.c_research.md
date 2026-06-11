# Research: sources/bpf-next/arch/riscv/kvm/vcpu_sbi_fwft.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/kvm/vcpu_sbi_fwft.c`
- Purpose and integration: implements SBI FWFT feature control plus KVM state-register plumbing for feature enable/lock/value state. It allocates per-vCPU FWFT configs in `init`, resets feature hardware-facing state, and exposes `KVM_REG_RISCV_SBI_FWFT` registers.
- Key symbols/config/deps/risks: core abstractions are `struct kvm_sbi_fwft_feature`, `features[]`, `kvm_fwft_get_feature()`, and the per-feature callbacks for misaligned exception delegation and, on `!CONFIG_32BIT`, pointer masking PMLEN. Study the split between SBI runtime access and one-reg access (`one_reg_access` toggles immediate CSR writes), feature support probing via ISA/CSR behavior, and the subtle lock semantics where only `SBI_FWFT_SET_FLAG_LOCK` is accepted.
