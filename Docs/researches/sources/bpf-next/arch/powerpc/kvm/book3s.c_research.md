# Research: sources/bpf-next/arch/powerpc/kvm/book3s.c

Source group: `group-000827-210c00e4079b`
Grouped report: `Docs/researches/groups/group-000827-210c00e4079b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s.c`
- Purpose: Core Book3S KVM glue/shared logic across PR and HV backends: interrupt queuing/delivery, register accessors, VM/vCPU ops dispatch, hypercall helpers, and module init.
- Important symbols/config:
  - Stats descriptors/headers: `kvm_vm_stats_desc`, `kvm_vcpu_stats_desc`, and matching headers.
  - Interrupt machinery:
    - `kvmppc_book3s_vec2irqprio()`
    - queue/dequeue helpers
    - `kvmppc_book3s_irqprio_deliver()`
    - `kvmppc_core_prepare_to_enter()`
    - `clear_irqprio()` special-cases decrementer and oneshot external interrupts.
  - Address translation helpers: `kvmppc_gpa_to_pfn()`, `kvmppc_xlate()`, `kvmppc_load_last_inst()`.
  - Register ABI functions: `kvm_arch_vcpu_ioctl_get/set_regs`, `get/set_sregs`, `kvmppc_get_one_reg()`, `kvmppc_set_one_reg()`.
  - VM/vCPU dispatch is mostly through `kvm->arch.kvm_ops`.
  - Hypercall/device bits: `kvmppc_h_logical_ci_load/store()`, XICS/XIVE IRQ routing helpers, module `init/exit`.
- Dependencies/integration:
  - This is the common front-end for backend-specific `kvm_ops`; PR/HV-specific code supplies the implementation.
  - Ties into XICS/XIVE, MMIO bus, CPU features (VSX), and generic KVM ioctls.
- Risks:
  - Many behavior branches hinge on `is_kvmppc_hv_enabled()`, nested-v2 checks, and optional IRQ controller presence.
  - `get_one_reg`/`set_one_reg` fallbacks are large ABI surfaces and easy to regress.
- Study notes:
  - Start here for shared control flow, then descend into PR/HV-specific MMU and entry code.
  - The interrupt pending bitmap plus delivery logic is a core conceptual model.
