# Research: sources/bpf-next/arch/x86/kvm/vmx/vmx.c

Source group: `group-000944-174d787f3cc2`
Grouped report: `Docs/researches/groups/group-000944-174d787f3cc2_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/vmx.c`

Core Intel VMX backend for KVM on x86. This file owns VMX capability discovery, VMCS configuration, per-vCPU VMX state lifecycle, VM-Enter/VM-Exit handling, guest/host state switching, MSR virtualization, interrupt/APIC virtualization, nested VMX plumbing, and mitigation/perf features such as EPT, VPID, PML, Intel PT, L1D flush, and Hyper-V enlightened VMCS.

Important symbols/configuration:
- Module parameters define runtime policy for major features: `enable_ept`, `enable_vpid`, `enable_unrestricted_guest`, `enable_ept_ad_bits`, `nested`, `enable_pml`, `enable_preemption_timer`, `enable_apicv`, `enable_ipiv`, `pt_mode`, `dump_invalid_vmcs`, and mitigation toggles like `vmentry_l1d_flush`.
- Global capability/config objects are central: `vmcs_config`, `vmx_capability`, `vmx_lbr_caps`, per-CPU `current_vmcs`, and `loaded_vmcss_on_cpu`.
- `setup_vmcs_config()` synthesizes the effective VMCS control words from required/optional control masks and hardware MSRs, while rejecting inconsistent host CPUs.
- vCPU execution hot paths are `vmx_vcpu_run()`, `vmx_vcpu_enter_exit()`, `__vmx_handle_exit()`, and the exit dispatch table `kvm_vmx_exit_handlers[]`.
- State management helpers cover CRs/segments/MSRs/TSC: `vmx_set_cr0()`, `vmx_set_cr4()`, `vmx_set_segment()`, `vmx_get_msr()/vmx_set_msr()`, `vmx_write_tsc_offset()`, `vmx_write_tsc_multiplier()`.
- Nested virtualization hooks are threaded throughout: `vmx_load_vmcs01()`, `vmx_put_vmcs01()`, `vmx_check_intercept()`, `vmx_get_l2_tsc_offset()`, `vmx_get_l2_tsc_multiplier()`, and numerous `nested_*` calls.
- APIC/interrupt virtualization is split across APICv, posted interrupts, x2APIC MSR bitmap handling, IRQ/NMI injection, and PIR-to-IRR sync via `vmx_sync_pir_to_irr()`.

Dependencies visible in this file:
- Heavy reliance on local KVM VMX/x86 internals from headers such as `nested.h`, `vmcs.h`, `vmcs12.h`, `vmx.h`, `lapic.h`, `mmu.h`, `pmu.h`, `posted_intr.h`, `hyperv.h`, `sgx.h`, and `x86_ops.h`.
- Uses low-level arch facilities directly: MSR/CPUID helpers, VMCS accessors, per-CPU data, static branches, CPU bug/capability checks, scheduler/CPU-hotplug interactions, and memory-management helpers.
- Hyper-V integration is optional but deep: enlightened VMCS enablement, nested flush assist, and VP assist page handling are compiled/activated conditionally.

Integration role:
- This is the main vendor-specific implementation behind KVM’s Intel path, wiring hardware behavior into the generic KVM x86 core through `vt_init_ops`/`vt_x86_ops` callbacks and exported VMX helpers.
- It mediates between generic KVM abstractions (`struct kvm_vcpu`, MMU, LAPIC, PMU, nested state) and raw VMX fields/MSRs/instructions.
- Initialization/teardown flows are layered: `vmx_init()` parses host support and registers the backend, `vmx_hardware_setup()` finalizes feature exposure and ops, `vmx_vcpu_create()/reset()/free()` manage per-vCPU resources, and `vmx_exit()` unwinds module-global state.

Risks and tricky areas:
- Hardware correctness depends on many feature/errata checks; mistakes in control synthesis, MSR bitmaps, or nested control filtering can cause VM-Fail, bad guest exposure, or silent corruption.
- Concurrency is subtle around CPU migration and CPU offline: loaded VMCS ownership, per-CPU lists, memory barriers, and `smp_call_function_single()` are critical.
- Security-sensitive paths are pervasive: L1TF/L1D flush, FB clear control, SPEC_CTRL passthrough, XFD/XFD_ERR, CET, SGX, and host MMIO buffer clearing.
- Real-mode/protected-mode/unrestricted-guest transitions are fragile; the code carries explicit fixups (`enter_rmode()`, `enter_pmode()`, `enter_lmode()`) and emulation fallbacks for invalid guest state.
- The exit path is performance critical but also high risk: fastpaths, nested reflection, event reinjection/vectoring, and special cases like EPT misconfig, PML full, and posted interrupts all interact.

Study notes:
- Read in layers: host capability setup (`setup_vmcs_config()`, `vmx_hardware_setup()`), per-vCPU VMCS init (`init_vmcs()`), guest state setters, run loop (`vmx_vcpu_run()`), then exit handling (`__vmx_handle_exit()` plus specific handlers).
- Track the distinction between vmcs01/vmcs02/vmcs12 and between “guest architectural state” vs “hardware-loaded state”; much of the complexity comes from keeping those views coherent.
- MSR handling is split three ways: common emulation, VMCS atomic load/store lists, and “user return MSRs”; understanding `vmx_setup_uret_msrs()` and `add_atomic_switch_msr()` helps explain many feature-specific cases.
- APIC virtualization and nested VMX are the densest integration points; they are good candidates for separate focused study passes.
