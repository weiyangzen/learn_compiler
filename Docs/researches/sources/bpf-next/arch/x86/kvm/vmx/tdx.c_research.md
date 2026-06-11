# Research: sources/bpf-next/arch/x86/kvm/vmx/tdx.c

Source group: `group-000943-746cf84549c4`
Grouped report: `Docs/researches/groups/group-000943-746cf84549c4_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/tdx.c`
- Purpose: main Intel TDX backend for KVM/VMX. It handles TDX hardware setup, TD/vCPU lifecycle, SEAMCALL orchestration, protected guest entry/exit, MMU integration for Secure EPT, TDVMCALL emulation, posted interrupts, and TDX-specific ioctls.
- Important symbols: lifecycle/state helpers around `struct kvm_tdx` / `struct vcpu_tdx`; `tdx_hardware_setup()`, `tdx_vm_init()`, `tdx_td_init()`, `tdx_td_finalize()`, `tdx_vcpu_init()`; guest run path `tdx_vcpu_run()` / `tdx_handle_exit()` / `tdx_vcpu_enter_exit()`; MMU hooks `tdx_sept_set_private_spte()`, `tdx_sept_link_private_spt()`, `tdx_sept_remove_private_spte()`, `tdx_track()`; userspace-facing TDVMCALL conversions such as `tdx_map_gpa()`, `tdx_emulate_mmio()`, `tdx_get_quote()`.
- Dependencies/config: depends on TDX architectural headers and SEAMCALL wrappers from `asm/tdx.h`, VMX/VT abstractions, posted interrupts, KVM MMU/TDP MMU, misc cgroup accounting, CPU hotplug, and tracing. Gated by `enable_tdx` and several VMX platform capabilities.
- Integration role: this file is the TDX-specific implementation layer beneath generic KVM x86 and VMX code. It installs external S-EPT hooks into `vt_x86_ops`, exposes TDX ioctls, and translates TDX module exits into KVM exit reasons and emulation paths.
- Risks: heavy concurrency and lifecycle complexity. Correctness depends on mmu_lock ordering, vCPU association/disassociation across CPUs, careful handling of `TDX_OPERAND_BUSY`, and teardown rules around HKID release and control-page reclamation. Several code paths intentionally leak pages or disable TDX on unrecoverable module inconsistencies.
- Study notes: break it into domains: hardware setup, VM/vCPU init, run/exit path, MMU/S-EPT hooks, and ioctl/userspace bridge. The comments are unusually rich and define many invariants explicitly.
