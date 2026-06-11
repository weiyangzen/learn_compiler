# Research: sources/bpf-next/arch/x86/kvm/vmx/main.c

Source group: `group-000941-6649d61b8488`
Grouped report: `Docs/researches/groups/group-000941-6649d61b8488_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/main.c`
Purpose: top-level VMX module initialization and, when `CONFIG_KVM_INTEL_TDX` is enabled, the VT dispatcher that multiplexes KVM x86 operations between classic VMX and TDX implementations.

Important symbols/configuration:
- Under `CONFIG_KVM_INTEL_TDX`, a large family of `vt_*` wrapper functions switch on `is_td()` / `is_td_vcpu()` and call either `tdx_*` or `vmx_*`.
- `static_assert(offsetof(struct vcpu_vmx, vt) == offsetof(struct vcpu_tdx, vt));` enforces common-embedded `vt` state layout.
- `VMX_REQUIRED_APICV_INHIBITS`: bitmask of APICv inhibit reasons required by VMX.
- `struct kvm_x86_ops vt_x86_ops`: exported runtime ops table wired mostly through `vt_op(...)`.
- `struct kvm_x86_init_ops vt_init_ops`: setup entrypoints and PMU ops.
- Module lifecycle: `vt_init()` does `vmx_init()`, computes max vCPU size/alignment across VMX/TDX, enables `KVM_X86_TDX_VM` capability when applicable, then calls `kvm_init()`. `vt_exit()` runs `kvm_exit()` then `vmx_exit()`.

Dependencies:
- Local VMX/TDX headers: `x86_ops.h`, `vmx.h`, `mmu.h`, `nested.h`, `pmu.h`, `posted_intr.h`, `tdx.h`, `tdx_arch.h`.
- Numerous `vmx_*`, `tdx_*`, and generic KVM helpers.

Integration role:
- This is the registration layer that presents Intel virtualization support to common KVM core.
- When TDX is compiled in, it normalizes the operation surface so userspace and higher KVM layers can interact through one `kvm_x86_ops` table while backend behavior diverges per VM type.

Risks:
- Many TDX wrappers intentionally return stubs/defaults instead of true state because TDX hides or forbids operations; callers must tolerate those semantic differences.
- Initialization order is critical: the comment notes `/dev/kvm` becomes visible only after `kvm_init()`, so backend capabilities must be finalized first.
- APIC, MSR interception, TLB management, and injection paths differ materially for TDX; incorrect dispatch would cause hard-to-debug guest failures.
- Formatting appears inconsistent in a few spots (`vt_vm_destroy`, `vt_deliver_interrupt` indentation), but no behavioral inference should be made from style alone.

Study notes:
- Read this file as a dispatch matrix: each wrapper documents what TDX forbids, virtualizes differently, or leaves to the TDX module.
- The wrappers are also useful as a concise inventory of the KVM x86 backend interface surface.
- For feature work, check whether a new `kvm_x86_ops` hook needs distinct TDX semantics before wiring it straight to VMX.
