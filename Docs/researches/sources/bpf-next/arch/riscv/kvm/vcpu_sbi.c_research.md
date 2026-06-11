# Research: sources/bpf-next/arch/riscv/kvm/vcpu_sbi.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/kvm/vcpu_sbi.c`
- Purpose and integration: central RISC-V KVM SBI dispatcher/state manager. It owns the extension registry `sbi_ext[]`, userspace-forward path, system-reset/reset-state helpers, `KVM_ONE_REG` exposure for extension enablement/state, and the main `kvm_riscv_vcpu_sbi_ecall()` execution path.
- Key symbols/config/deps/risks: `CONFIG_RISCV_SBI_V01` and `CONFIG_RISCV_PMU_SBI` install stub unavailable extensions; `kvm_vcpu_sbi_find_ext()` matches SBI extid ranges while `riscv_vcpu_get_sbi_ext()` maps KVM extension indices. Study the distinction between extid range matching and `ext_status[]` index state, the v0.1 `a1` return special case, and that multi-enable/disable helpers ignore per-extension errors while `get_multi` depends on caller-zeroed `reg_val`.
