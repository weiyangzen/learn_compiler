# Research: sources/bpf-next/arch/riscv/kvm/vcpu_sbi_hsm.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/kvm/vcpu_sbi_hsm.c`
- Purpose and integration: implements SBI Hart State Management using KVM vCPU power-state primitives. It starts/stops target vCPUs, reports stopped/suspended/started state, and maps retentive suspend to `kvm_riscv_vcpu_wfi()`.
- Key symbols/config/deps/risks: `kvm_sbi_hsm_vcpu_start/stop/get_status()` use `mp_state_lock`, `kvm_get_vcpu_by_id()`, `__kvm_riscv_vcpu_power_on/off()`, and `kvm_riscv_vcpu_sbi_request_reset()`. Study lock coverage around target state transitions and the limited suspend support: non-retentive suspend is explicitly unsupported.
