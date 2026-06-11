# Research: sources/bpf-next/arch/x86/kvm/vmx/hyperv.c

Source group: `group-000941-6649d61b8488`
Grouped report: `Docs/researches/groups/group-000941-6649d61b8488_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/hyperv.c`
Purpose: implements Hyper-V enlightened VMCS support for nested VMX, including capability exposure, control filtering, eVMCS enablement, and Hyper-V-specific flush/exit behavior.

Important symbols/configuration:
- `nested_get_evmptr()`: reads current enlightened VMCS pointer from the Hyper-V VP assist page, rejecting unavailable/disabled states with `EVMPTR_INVALID`.
- `nested_get_evmcs_version()`: reports supported version range as `(max << 8) | min`, currently `1..KVM_EVMCS_VERSION`, gated on VMX support and runtime enablement.
- `evmcs_supported_ctrls[][]`: per-control supported-bit masks for legacy eVMCS v1; secondary exec explicitly masks out `SECONDARY_EXEC_TSC_SCALING`.
- `evmcs_has_perf_global_ctrl()`: guest-CPUID-based quirk gate for PERF_GLOBAL_CTRL fields.
- `nested_evmcs_filter_control_msr()`: masks VMX control MSR values to eVMCS-supported subsets.
- `nested_evmcs_check_controls()`: validates `vmcs12` control fields against eVMCS limitations.
- `nested_enable_evmcs()`: flips `vmx->nested.enlightened_vmcs_enabled`.
- `nested_evmcs_l2_tlb_flush_enabled()`: checks Hyper-V enlightenment flags for nested flush hypercalls.
- `vmx_hv_inject_synthetic_vmexit_post_tlb_flush()`: emits a synthetic nested VM-exit after flush.

Dependencies:
- Local VMX stack: `x86.h`, `hyperv.h`, `nested.h`, `vmcs.h`, `vmx.h`, `trace.h`, plus `../cpuid.h`.
- Hyper-V per-vCPU data via `to_hv_vcpu()`.
- Nested VMX structures like `struct vmcs12` and helpers like `nested_vmx_vmexit()`.

Integration role:
- Sits between generic nested VMX state and Hyper-V’s Enlightened VMCS contract.
- Filters what a nested Hyper-V guest can observe/program so KVM only exposes fields that the eVMCS format actually carries.

Risks:
- CPUID/field-support quirks are guest-compatibility sensitive; `evmcs_has_perf_global_ctrl()` exists specifically because some Windows guests misbehave otherwise.
- Control validation intentionally drops high 32 bits of `vm_function_control`; callers must understand that this is a KVM limitation, not general VMX behavior.
- If userspace enables eVMCS but guest CPUID or assist page state is inconsistent, helpers may silently force fallback behavior.

Study notes:
- Distinguish “Hyper-V enabled” from “eVMCS explicitly enabled”; this file enforces both at different layers.
- The MSR filtering switch is a compact map of which architectural VMX controls survive the eVMCS transport.
