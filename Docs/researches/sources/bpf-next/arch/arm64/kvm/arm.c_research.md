# Research: sources/bpf-next/arch/arm64/kvm/arm.c

Source group: `group-000735-3087f17ddfb8`
Grouped report: `Docs/researches/groups/group-000735-3087f17ddfb8_research.md`

## `sources/bpf-next/arch/arm64/kvm/arm.c`
- Purpose: main arm64 KVM control file. It owns module bring-up/teardown, VM/vCPU lifecycle, VM/vCPU ioctls, the guest run loop, IRQ injection plumbing, and EL2/hyp initialization for VHE, nVHE, protected KVM, and nested virtualization.
- Important symbols/config:
  - `kvm_mode` plus `early_param("kvm-arm.mode", ...)` select `none`, default nVHE/VHE, protected KVM, or nested mode.
  - `kvm_wfi_trap_policy` / `kvm_wfe_trap_policy` control whether `WFI/WFE` traps are cleared from `HCR_EL2`.
  - `vm_ioctl_caps[]` and `kvm_get_cap_for_kvm_ioctl()` map ioctls to `KVM_CAP_*`.
  - `kvm_vm_ioctl_enable_cap()` and `kvm_vm_ioctl_check_extension()` are the capability gatekeepers for per-VM features like MTE, SEA-to-user, writable impl-ID regs, eager split chunk size, SVE, PMU, ptrauth, nested virt, etc.
  - `kvm_arch_init_vm()`, `kvm_arch_destroy_vm()`, `kvm_arch_vcpu_create()`, `kvm_arch_vcpu_load()`, `kvm_arch_vcpu_ioctl_run()` are the core VM/vCPU lifecycle entry points.
  - `init_hyp_mode()`, `init_subsystems()`, `kvm_arm_init()` are the EL2 bootstrap path.
- Dependencies:
  - Heavy coupling to stage-2 MMU, VGIC, timer, PMU, PSCI, sysreg emulation, nested KVM, pKVM, ptrauth, FGT, and hyp-side per-CPU data.
  - Uses both generic KVM infrastructure (`kvm_init`, requests, dirty ring, memslots, irqfd/irqbypass) and arm64-specific EL2 helpers (`kvm_call_hyp*`, `read_sanitised_ftr_reg`, `cpus_have_final_cap`).
- Integration role:
  - Central orchestrator between userspace ioctls and lower-level arm64 KVM subsystems.
  - Computes what a VM/vCPU is allowed to expose, then wires that into runtime state (`HCR_EL2`, VMID allocation, sysreg finalization, VGIC/timer/PMU load-save, protected-hyp handles).
  - The run loop sequences request handling, non-preemptible hwstate flush/sync, guest entry/exit, and exit delivery back to userspace.
- Risks:
  - Ordering is fragile: many paths depend on lock nesting (`kvm->lock`, `config_lock`, `slots_lock`), request ordering, and explicit barriers around guest mode transitions.
  - Initialization/cleanup is multi-phase and mode-dependent; error unwinding differs for normal KVM vs protected KVM.
  - Capability changes are intentionally blocked once vCPUs or memslots exist; callers that assume late mutation will fail.
  - Hyp-mode setup mixes per-CPU allocations, custom mappings, vector-slot selection, PM notifiers, and CPU feature finalization; regressions here can be boot-fatal.
- Study notes:
  - Read this as four layers: ioctl/capability surface, VM/vCPU lifecycle, guest execution loop, and EL2 bootstrap.
  - Track all `is_protected_kvm_enabled()` branches separately; they materially change allocation, load/put, CPU init, and teardown behavior.
  - The `kvm_arch_vcpu_ioctl_run()` loop is the best anchor for understanding runtime control flow.
