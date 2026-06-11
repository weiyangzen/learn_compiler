# Research: sources/bpf-next/arch/x86/kvm/vmx/x86_ops.h

Source group: `group-000945-16707e0207b0`
Grouped report: `Docs/researches/groups/group-000945-16707e0207b0_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/x86_ops.h`
Purpose: declaration header for the VMX implementation of KVM’s x86 backend ops. It enumerates lifecycle, run-loop, register/state management, interrupt/APIC, MMU/TLB, nested/TDX-adjacent, and userspace ioctl entry points implemented elsewhere.

Important symbols/configuration:
- Initialization surface: `vmx_hardware_setup()`, `vmx_hardware_unsetup()`, processor compatibility and per-CPU virtualization enable/disable functions.
- Global ops objects: `vt_x86_ops` and `vt_init_ops` exported as `__initdata`.
- VM/vCPU lifecycle: `vmx_vm_init/destroy`, `vmx_vcpu_precreate/create/free/reset/load/put/pre_run/run`.
- Exit/emulation path: `vmx_handle_exit`, `vmx_handle_exit_irqoff`, instruction skip/update/check helpers, MSR get/set hooks.
- SMM hooks under `CONFIG_KVM_SMM`.
- State accessors/mutators: segments, CPL, CR0/CR4/EFER, IDT/GDT, DR7, rflags, MMU root load, TLB flush variants.
- Interrupt/APIC path: inject/cancel IRQ/NMI/exception, window enable, CR8 intercept updates, APICv helpers, PIR/IRR sync.
- TSC/dirty logging/hv timer support, with `CONFIG_X86_64` guard for Hyper-V timer functions.
- TDX declarations under `CONFIG_KVM_INTEL_TDX`, mirroring much of the VMX surface for trust-domain guests.

Dependencies/integration:
- Includes only `linux/kvm_host.h` and local `x86.h`, reflecting its role as an interface declaration layer rather than implementation logic.
- This is effectively the contract between generic KVM x86 core and the VMX backend, plus a parallel TDX backend when enabled.

Risks:
- Large API surface means interface drift is possible; behavior cannot be validated from this file alone.
- Conditional compilation splits VMX behavior across `CONFIG_KVM_SMM`, `CONFIG_X86_64`, and `CONFIG_KVM_INTEL_TDX`; call availability depends on build shape.
- The coexistence of VMX and TDX entry points suggests careful backend dispatch is required elsewhere.

Study notes:
- Use this as an index to the VMX subsystem: it names the major execution phases and responsibilities.
- The TDX block is especially useful for spotting where the VMX backend has been abstracted enough to support a second Intel virtualization path.
