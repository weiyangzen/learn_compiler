# Research: sources/bpf-next/arch/arm64/kvm/hyp/vhe/switch.c

Source group: `group-000738-71a774e448f6`
Grouped report: `Docs/researches/groups/group-000738-71a774e448f6_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/vhe/switch.c`
- Purpose: main VHE guest run loop and EL2 trap/world-switch control for arm64 KVM.
- Important symbols: `__compute_hcr()` builds the effective `HCR_EL2`, including nested virtualization handling; `__activate_traps()` / `__deactivate_traps()` switch trap state, timers, vectors, and CPTR; `kvm_vcpu_load_vhe()` / `kvm_vcpu_put_vhe()` perform load/put sequencing; `__kvm_vcpu_run_vhe()` is the actual guest enter/exit loop.
- Fast-path trap handling: `kvm_hyp_handle_timer()`, `kvm_hyp_handle_eret()`, `kvm_hyp_handle_tlbi_el2()`, `kvm_hyp_handle_cpacr_el1()`, `kvm_hyp_handle_zcr_el2()` try to resolve selected sysreg traps entirely in EL2. `hyp_exit_handlers[]` maps ESR exception classes to handlers.
- Nested/VHE specifics: `__compute_hcr()` merges guest HCR with host constraints, manages `VNCR_EL2`, and tracks `VCPU_IN_HYP_CONTEXT`. `fixup_guest_exit()` repairs guest-visible PSTATE mode for nested hyp-context runs before generic exit fixup.
- Dependencies: extensive KVM/ARM64 internals including sysreg save/restore, FPSIMD, timers, debug monitors, vectors, nested virtualization helpers, TLBI emulation, and guest exception entry.
- Integration role: central execution engine for VHE systems, tying together sysreg state, stage-2 MMU activation, trap routing, guest entry, exit fixup, and panic recovery.
- Risks: this file sits on multiple architectural fault lines: nested virtualization, VHE/nVHE differences, timer offset semantics, direct EL2 trap emulation, and erratum workarounds. Small ordering bugs around `isb/dsb`, `HCR_EL2.TGE`, or sysreg save/restore would be catastrophic.
- Study notes: trace one run through `kvm_vcpu_load_vhe()` -> `__kvm_vcpu_run_vhe()` -> `fixup_guest_exit()` -> `kvm_vcpu_put_vhe()`. The helper handlers are mostly optimized escape hatches to avoid full host exits.
