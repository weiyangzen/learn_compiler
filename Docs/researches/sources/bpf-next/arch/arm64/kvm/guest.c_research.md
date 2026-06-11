# Research: sources/bpf-next/arch/arm64/kvm/guest.c

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/guest.c`
- Purpose: userspace-facing arm64 vCPU register/event ioctl plumbing plus stats descriptors and MTE tag copy support.
- Important symbols/config:
  core-reg helpers `core_reg_offset_is_vreg()`, `core_reg_size_from_offset()`, `core_reg_addr()`, `get_core_reg()`, `set_core_reg()`;
  SVE helpers `get_sve_vls()`, `set_sve_vls()`, `sve_reg_to_region()`, `get_sve_reg()`, `set_sve_reg()`;
  enumeration paths `kvm_arm_num_regs()`, `kvm_arm_copy_reg_indices()`, `kvm_arm_get_reg()`, `kvm_arm_set_reg()`;
  events `__kvm_arm_vcpu_get_events()`, `__kvm_arm_vcpu_set_events()`;
  `kvm_vm_ioctl_mte_copy_tags()`.
- Dependencies/integration:
  bridges UAPI register IDs to `vcpu->arch.ctxt`, SVE backing storage, firmware regs, and sysreg tables.
  uses nested-virt checks (`vcpu_has_nv()`), SVE finalization state, PMU/timer/pvtime attribute ops, and MTE memory slot/page helpers.
- Risks:
  register-ID validation is subtle; mixing `KVM_REG_ARM_CORE` V-register access with SVE-enabled vCPUs is rejected to avoid aliasing.
  `set_core_reg()` must enforce legal PSTATE modes across AArch32/AArch64/nested EL2, and truncates GPRs for 32-bit modes.
  MTE tag copy path holds `slots_lock` and touches guest memory page-by-page; dirty logging and ZONE_DEVICE are explicitly rejected.
- Study notes:
  most `*_ioctl_get/set_*regs` stubs return `-EINVAL`; arm64 prefers `KVM_{GET,SET}_ONE_REG`.
  SVE register slicing is currently hardcoded to one slice, so UAPI shape is wider than current implementation needs.
