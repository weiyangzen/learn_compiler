# Research: sources/bpf-next/arch/x86/kvm/vmx/vmx_onhyperv.c

Source group: `group-000945-16707e0207b0`
Grouped report: `Docs/researches/groups/group-000945-16707e0207b0_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/vmx_onhyperv.c`
Purpose: Hyper-V-specific eVMCS control sanitization. It trims KVM’s computed VMCS control capabilities down to what enlightened VMCS v1 can actually represent.

Important symbols/configuration:
- `DEFINE_STATIC_KEY_FALSE(__kvm_is_using_evmcs)`: runtime jump-label switch indicating eVMCS mode.
- `evmcs_check_vmcs_conf(field, ctrl)`: macro that masks unsupported control bits using `EVMCS1_SUPPORTED_*` masks, warns once if KVM tried to use a control with no eVMCS representation.
- `evmcs_sanitize_exec_ctrls(struct vmcs_config *vmcs_conf)`: applies that masking to primary, pin-based, secondary, tertiary, entry, and exit controls.

Dependencies/integration:
- Depends on `capabilities.h` for `struct vmcs_config` and on `vmx_onhyperv.h` for eVMCS constants/types.
- This is a bridge layer between generic VMX capability discovery and the Hyper-V enlightened VMCS ABI.

Risks:
- The comment states KVM assumes “latest known eVMCSv1 revision”; if new VMX controls appear without matching eVMCS field definitions, KVM silently drops them after a one-time warning.
- Sanitization is lossy by design; behavior differences between native VMCS and eVMCS setups may be easy to miss.

Study notes:
- This file is tiny but important: it shows that eVMCS support is constrained by field encoding availability, not just by architectural VMX MSRs.
- The warning path is effectively an update detector for future VMX/eVMCS drift.
