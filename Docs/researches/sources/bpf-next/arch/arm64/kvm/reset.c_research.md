# Research: sources/bpf-next/arch/arm64/kvm/reset.c

Source group: `group-000739-10556196d780`
Grouped report: `Docs/researches/groups/group-000739-10556196d780_research.md`

## `sources/bpf-next/arch/arm64/kvm/reset.c`
Purpose: vCPU reset/finalization logic plus global KVM IPA/SVE capability limits.

Important symbols/configuration:
- Global caps: `kvm_ipa_limit`, `kvm_host_sve_max_vl`, `kvm_sve_max_vl`.
- SVE setup: `kvm_arm_init_sve()`, `kvm_vcpu_enable_sve()`, `kvm_vcpu_finalize_sve()`, `kvm_arm_vcpu_finalize()`, `kvm_arm_vcpu_is_finalized()`.
- Reset path: `kvm_reset_vcpu()`.
- Cleanup: `kvm_arm_vcpu_destroy()`.
- IPA sizing: `kvm_set_ipa_limit()`, `kvm_get_pa_bits()`, `get_kvm_ipa_limit()`.

Dependencies/integration:
- Uses SVE/fpsimd helpers, timer reset, sysreg reset, hyp sharing/unsharing, nested helpers, and PSCI-provided `reset_state`.
- `nested.c` consumes `kvm_get_pa_bits()` for nested S2 configuration.

Risks:
- SVE configuration is partially deferred; guest SVE must be finalized before execution.
- Reset handles both unloaded and loaded vCPUs, so preemption and put/load ordering matter.
- IPA limit may be reduced by PAGE_SIZE/LPA2 constraints, impacting guest/VMM compatibility.

Study notes:
- `kvm_reset_vcpu()` is the key function: core regs, sysregs, PSCI overrides, pending-exception cleanup, then timer reset.
- `kvm_set_ipa_limit()` explains the host-wide stage-2 size policy.
