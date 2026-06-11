# Research: sources/bpf-next/include/kvm/arm_arch_timer.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/kvm/arm_arch_timer.h`
- Purpose: declarations and inline helpers for KVM/arm guest timer virtualization state.
- Important symbols/configuration: enums `kvm_arch_timers` and `kvm_arch_timer_regs`; `struct arch_timer_context` holds emulated timer state, offsets, irq level, timer identity, and load-state tracking; `struct arch_timer_vm_data` stores VM-wide offsets and PPIs; convenience macros map between `vcpu`, timer slots, and IRQ metadata; inline helpers `has_broken_cntvoff()`, `has_cntpoff()`, `timer_get_offset()`, `timer_set_offset()`.
- Dependencies/integration: depends on KVM vCPU layout, hrtimers, GICv5 IRQ encoding macros, arm64 capability checks, and static key `broken_cntvoff_key`.
- Risks: offset handling is split between VM-wide and VCPU-local pointers, so callers must know which fields are valid; `timer_set_offset()` warns and refuses updates when no VM offset exists.
- Study notes: the header mixes pure declarations with layout-sensitive container macros like `timer_context_to_vcpu()`, which are critical for tracing timer ownership.
