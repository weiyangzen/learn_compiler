# Research: sources/bpf-next/arch/arm64/kvm/trace_arm.h

Source group: `group-000740-bb3b0e9d93d9`
Grouped report: `Docs/researches/groups/group-000740-bb3b0e9d93d9_research.md`

## `sources/bpf-next/arch/arm64/kvm/trace_arm.h`
Main arm64 KVM tracepoint definitions for guest entry/exit, faults, MMIO, cache toggles, timer activity, and nested exception/sysreg forwarding paths.

- Purpose: declare runtime observability points for the generic arm64 KVM execution path.
- Important symbols/configuration: trace events include `kvm_entry`, `kvm_exit`, `kvm_guest_fault`, `kvm_mmio_emulate`, `kvm_set_way_flush`, `kvm_toggle_cache`, timer events (`kvm_timer_*`), and nested virtualization events (`kvm_nested_eret`, `kvm_inject_nested_exception`, `kvm_forward_sysreg_trap`).
- Dependencies: uses arm64 exception-class helpers, timer helpers, `vcpu` register accessors, and symbolic trace print maps such as `kvm_arm_exception_type`, `kvm_mode_names`.
- Integration role: consumed by trap/emulation code like `sys_regs.c`, timer code, and nested-virt paths for diagnostics and performance analysis.
- Risks: tracepoints embed architectural fields and raw values; schema changes affect tooling/parsers. They also dereference `vcpu` state in fast paths, so trace enablement cost matters.
- Study notes: useful for reconstructing runtime control flow; especially relevant when studying sysreg traps and timer emulation.
