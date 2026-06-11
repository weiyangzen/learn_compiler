# Research: sources/bpf-next/arch/x86/kvm/vmx/hyperv_evmcs.h

Source group: `group-000941-6649d61b8488`
Grouped report: `Docs/researches/groups/group-000941-6649d61b8488_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/hyperv_evmcs.h`
Purpose: common definitions for Enlightened VMCS support shared by both “Hyper-V on KVM” and “KVM on Hyper-V”, including supported-control masks and generic field lookup helpers.

Important symbols/configuration:
- `KVM_EVMCS_VERSION 1`.
- `EVMCS1_SUPPORTED_*` masks define which VMX pin/procbased/secondary/tertiary/entry/exit/vmfunc controls eVMCS v1 can carry.
- `struct evmcs_field { u16 offset; u16 clean_field; }`.
- Externs: `vmcs_field_to_evmcs_1[]`, `nr_evmcs_1_fields`.
- `evmcs_field_offset()`: encoding-to-offset lookup with hole detection (`offset == 0`) and optional clean-field return.
- `evmcs_read_any()`: reuses `vmcs12_read_any()` to read an eVMCS field at a known offset.

Dependencies:
- `<hyperv/hvhdk.h>` for Hyper-V enlightened VMCS definitions/constants.
- Local `capabilities.h` and `vmcs12.h`.

Integration role:
- Defines the contract for all eVMCS control filtering and field translation code.
- Encodes the format limitations that `hyperv.c` later enforces against guest-visible MSRs and nested control checks.

Risks:
- Supported-control masks are policy and ABI at once; if they drift from actual eVMCS layout support, nested guests may see unsupported bits or lose usable ones.
- `evmcs_field_offset()` uses `offset == 0` as a sentinel; that is safe only because `revision_id` is direct-access and not VMCS-encoded.
- `evmcs_read_any()` relies on layout compatibility assumptions between `vmcs12` field-reading logic and `hv_enlightened_vmcs`.

Study notes:
- The long unsupported-field comment is a concise map of eVMCS v1 gaps versus full VMCS.
- This header is the best entry point for understanding what eVMCS v1 can and cannot represent.
