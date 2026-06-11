# Research: sources/bpf-next/arch/x86/kvm/svm/svm.c

Source group: `group-000940-000111e57ea0`
Grouped report: `Docs/researches/groups/group-000940-000111e57ea0_research.md`

## `sources/bpf-next/arch/x86/kvm/svm/svm.c`
- Purpose: main AMD SVM backend for KVM. It owns hardware/module setup, per-CPU/per-vCPU allocation, VMCB initialization, guest entry/exit orchestration, intercept handling, nested SVM, SEV/SEV-ES/SNP hooks, AVIC/APICv hooks, Hyper-V-on-SVM hooks, and registration of `svm_x86_ops`.
- Important configuration surface is mostly module parameters and feature gates: `npt_enabled`, `nested`, `nrips`, `vls`, `vgif`, `lbrv`, `tsc_scaling`, `intercept_smi`, `vnmi`, `enable_mediated_pmu`, pause-loop controls (`pause_filter_*`), and debug switch `dump_invalid_vmcb`. `svm_hardware_setup()` finalizes what survives based on host CPUID/CONFIG.
- Core execution path: `svm_vcpu_run()` prepares registers/VMCB, handles SPEC_CTRL/LBR/TSC/CR8 synchronization, enters via assembly (`__svm_vcpu_run` / `__svm_sev_es_vcpu_run`), then normalizes exit state and dispatches through `svm_handle_exit()`, `svm_invoke_exit_handler()`, and `svm_exit_handlers[]`. Fastpath exits are split out in `svm_exit_handlers_fastpath()`.
- State management is centered on `vmcb01` vs `current_vmcb` and nested `vmcb02`. `init_vmcb()`, `svm_vcpu_reset()`, `svm_switch_vmcb()`, `svm_recalc_intercepts()`, `svm_write_tsc_offset()`, and `svm_load_mmu_pgd()` show the main VMCB lifecycle. Dirty/clean handling is delegated to helpers from `svm.h`.
- Major dependency clusters: common KVM x86/MMU/emulation code, nested-SVM helpers, SEV codepaths, AVIC, PMU virtualization, Hyper-V enlightenments, and x86 CPU mitigations. The file is effectively the integration hub for all SVM-specific subsystems.
- Visible risk areas: feature interaction complexity is very high, especially around nested SVM plus SEV(-ES/-SNP), GIF/vGIF/vNMI, and MSR intercept recomputation. There are also hardware-errata-specific branches (`erratum_383`, SEV erratum 1096 logic) and security-sensitive state transitions around `SPEC_CTRL`, `DEBUGCTL`, bus lock exits, and interrupt reinjection.
- Study notes: track flows by responsibility rather than top-to-bottom. A useful reading order is `svm_hardware_setup()` -> `init_vmcb()` -> `svm_vcpu_run()` -> `svm_handle_exit()` -> selected handlers (`npf_interception`, `msr_interception`, `gp_interception`, nested paths). Also note that some behavior is deliberately split: e.g. machine-check handling is partly in `svm_handle_exit_irqoff()` while `mc_interception()` itself is minimal.
