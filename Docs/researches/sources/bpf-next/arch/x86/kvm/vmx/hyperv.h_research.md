# Research: sources/bpf-next/arch/x86/kvm/vmx/hyperv.h

Source group: `group-000941-6649d61b8488`
Grouped report: `Docs/researches/groups/group-000941-6649d61b8488_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/hyperv.h`
Purpose: lightweight public interface for Hyper-V/eVMCS support in the VMX code, with config-dependent inline helpers and function declarations.

Important symbols/configuration:
- Sentinel values: `EVMPTR_INVALID`, `EVMPTR_MAP_PENDING`.
- `enum nested_evmptrld_status`: outcome categories for loading an enlightened VMCS pointer.
- Under `CONFIG_KVM_HYPERV`:
  - `evmptr_is_valid()`, `evmptr_is_set()`.
  - `nested_vmx_is_evmptr12_valid()` / `_set()`.
  - `nested_vmx_evmcs()`: returns `vmx->nested.hv_evmcs`.
  - `guest_cpu_cap_has_evmcs()`: requires Hyper-V CPUID enablement plus explicit eVMCS enablement.
  - Prototypes for runtime helpers implemented in `hyperv.c`.
- Without `CONFIG_KVM_HYPERV`, helpers degrade to constant-false/`NULL`.

Dependencies:
- `<linux/kvm_host.h>`, `vmcs12.h`, `vmx.h`.

Integration role:
- Gives the rest of VMX/nested code a small API surface for checking eVMCS state without sprinkling Hyper-V config guards everywhere.

Risks:
- The non-Hyper-V branch only provides a subset of helpers; code including this header must remain compatible with missing runtime symbols when the feature is off.
- `guest_cpu_cap_has_evmcs()` is a policy check, not merely a hardware check.

Study notes:
- There is a useful distinction between pointer “set” and pointer “valid”; `EVMPTR_MAP_PENDING` counts as set but not valid.
- This header is mostly about compile-time feature elision and API normalization.
