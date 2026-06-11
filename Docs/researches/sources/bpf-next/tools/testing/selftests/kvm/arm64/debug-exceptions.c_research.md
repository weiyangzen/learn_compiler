# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/debug-exceptions.c

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/debug-exceptions.c`
- Purpose: broad arm64 debug exception coverage for software breakpoints, hardware breakpoints, watchpoints, single-step, OS lock interactions, linked/context-aware breakpoints, and userspace-driven single-step over `KVM_RUN`.
- Important symbols: register programming macros (`GEN_DEBUG_WRITE_REG`), `reset_debug_state()`, `install_hw_bp()/install_wp()/install_ss()/install_*_ctx()`, guest exception handlers, `test_single_step_from_userspace()`, `test_guest_debug_exceptions_all()`.
- Dependencies/integration: depends on descriptor-table/sync-handler installation, low-level system register access, and KVM guest-debug UAPI (`KVM_GUESTDBG_*`).
- Integration role: one path validates guest-handled exceptions; a separate path validates userspace single-step exits (`KVM_EXIT_DEBUG`) while the guest touches debug registers.
- Risks: correctness depends on host-exposed debug resource counts from `ID_AA64DFR0_EL1`; exclusive-access interactions are explicitly avoided in the single-step guest due to forward-progress hazards.
- Study notes: the file is both functional test and ABI coverage for KVM’s debug virtualization; `debug_version()` and the BRP/WRP/CTX loops define the supported search space.
