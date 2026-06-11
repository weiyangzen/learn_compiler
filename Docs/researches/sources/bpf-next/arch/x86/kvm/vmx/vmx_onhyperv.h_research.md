# Research: sources/bpf-next/arch/x86/kvm/vmx/vmx_onhyperv.h

Source group: `group-000945-16707e0207b0`
Grouped report: `Docs/researches/groups/group-000945-16707e0207b0_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/vmx_onhyperv.h`
Purpose: Hyper-V enlightened VMCS access layer. It provides inline eVMCS field reads/writes, runtime mode checks, and the VP-assist-page load path used when KVM runs VMX on Hyper-V.

Important symbols/configuration:
- `current_evmcs`: casts per-CPU `current_vmcs` to `struct hv_enlightened_vmcs *`.
- Under `IS_ENABLED(CONFIG_HYPERV)`:
  - `DECLARE_STATIC_KEY_FALSE(__kvm_is_using_evmcs)` and `kvm_is_using_evmcs()` expose the runtime mode switch.
  - `get_evmcs_offset()` uses `evmcs_field_offset()` and warns on unsupported fields.
  - `evmcs_write64/32/16()` and `evmcs_read64/32/16()` perform direct structure-offset access and clear the corresponding `hv_clean_fields` bit on write.
  - `evmcs_load(u64 phys_addr)` programs the Hyper-V VP assist page (`current_nested_vmcs`, `enlighten_vmentry`) and optionally enables `directhypercall` when nested flush hypercalls are supported.
- Under `!CONFIG_HYPERV`, all helpers are stubbed out to safe no-ops/zero.

Dependencies/integration:
- Depends on Hyper-V ABI headers (`hvhdk.h`, `mshyperv.h`), jump labels, eVMCS layout helpers (`hyperv_evmcs.h`), and nested VMCS definitions (`vmcs12.h`).
- Called transparently by generic VMCS accessors in `vmx_ops.h`; most higher layers do not need to distinguish native VMCS vs eVMCS.
- `evmcs_load()` ties VMX state changes into Hyper-V per-CPU assist-page state.

Risks:
- Field access is offset-based pointer arithmetic into `struct hv_enlightened_vmcs`; layout drift would be catastrophic.
- Unsupported field accesses are warned and ignored/zeroed, so failures may degrade behavior rather than crash loudly.
- `evmcs_load()` assumes all CPUs have valid VP assist pages once eVMCS is enabled; it guards this with `KVM_BUG_ON`, meaning setup bugs become hard failures.

Study notes:
- This file is the core ABI shim: generic VMCS operations can switch to eVMCS with a static key and identical call sites.
- Clearing `hv_clean_fields` on every write is the key coherence mechanism to notice.
