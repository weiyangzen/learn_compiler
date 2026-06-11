# Research: sources/bpf-next/arch/arm64/kvm/trace_handle_exit.h

Source group: `group-000740-bb3b0e9d93d9`
Grouped report: `Docs/researches/groups/group-000740-bb3b0e9d93d9_research.md`

## `sources/bpf-next/arch/arm64/kvm/trace_handle_exit.h`
Tracepoints focused on VM-exit handling, sysreg accesses, HVC/WFx events, and guest debug state changes.

- Purpose: provide observability for exit reasons and sysreg trap handling details.
- Important symbols/configuration: `kvm_wfx_arm64`, `kvm_hvc_arm64`, `kvm_arm_set_dreg32`, `kvm_handle_sys_reg`, `kvm_sys_access`, and `kvm_set_guest_debug`.
- Dependencies: includes `sys_regs.h` so `kvm_sys_access` can log decoded `sys_reg_params` and `sys_reg_desc`.
- Integration role: `perform_access()` in `sys_regs.c` emits `trace_kvm_sys_access`, making this file directly relevant to understanding trapped register traffic.
- Risks: `kvm_sys_access`’s fast-assign block redundantly assigns `Op0` twice; harmless, but a sign these trace schemas deserve scrutiny. Trace payloads are ABI-like for tracing consumers.
- Study notes: if investigating which descriptors are actually hit, this is the tracepoint set to watch.
