# Research: sources/bpf-next/arch/powerpc/kvm/booke.c

Source group: `group-000831-b5a6abc8434c`
Grouped report: `Docs/researches/groups/group-000831-b5a6abc8434c_research.md`

## `sources/bpf-next/arch/powerpc/kvm/booke.c`
- Purpose: core BookE KVM execution engine for PowerPC, covering guest entry/exit, exception prioritization and injection, timer/watchdog handling, register ioctls, guest debug, and VM/vCPU lifecycle glue.
- Important symbols: `kvmppc_booke_irqprio_deliver()` is the exception delivery policy engine; `kvmppc_handle_exit()` is the central exit dispatcher; `kvmppc_vcpu_run()` drives host/guest transitions; `kvmppc_set_msr()`, `kvmppc_set_tcr()`, and `kvmppc_set_tsr()` keep guest architectural state coherent with timers and feature units.
- State/config role: stats descriptors/hardcoded headers define KVM stats layout; BookE interrupt priorities come from `booke.h`; feature blocks for `CONFIG_SPE`, `CONFIG_ALTIVEC`, and `CONFIG_KVM_BOOKE_HV` materially change state handling.
- Dependencies: depends on arch-specific MMU helpers, timing/accounting helpers, BookE assembly entry code, KVM request infrastructure, and CPU feature detection for SPE/FPU/Altivec/debug semantics.
- Integration role: this is the central subarch implementation behind user ioctls (`get_regs`, `set_regs`, `get_sregs`, `set_guest_debug`, `get/set_one_reg`) and the runtime bridge to low-level assembly in `booke_interrupts.S`.
- Risks: interrupt delivery is priority-ordered and MSR-gated, so subtle changes can break nesting or masked-pending behavior; watchdog logic mixes timer callbacks, TSR/TCR atomics, and userspace exits; exit handling must preserve exact host/guest register state across many feature combinations.
- Study notes: read in layers: first the interrupt queueing/delivery helpers, then the guest run/exit loop, then the ioctl state surfaces. The file is broad, but most paths funnel through `kvmppc_core_prepare_to_enter()` and `kvmppc_handle_exit()`.
