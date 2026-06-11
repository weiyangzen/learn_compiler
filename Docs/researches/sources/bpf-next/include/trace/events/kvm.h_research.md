# Research: sources/bpf-next/include/trace/events/kvm.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/kvm.h`
- Purpose: central KVM trace header for userspace exits, IRQ injection/ack, MMIO, async PF, halt-poll tuning, dirty-ring activity, notifier invalidations, and optional memory-attribute updates.
- Important symbols: symbolic exit reason table `kvm_trace_exit_reason`, `kvm_set_irq`, `kvm_ack_irq`, `kvm_mmio`, async-PF event classes, dirty-ring events, and notifier-related events. Helper macros emit grow/shrink variants of `kvm_halt_poll_ns`.
- Dependencies/integration: gated by multiple Kconfig options (`CONFIG_HAVE_KVM_IRQCHIP`, `CONFIG_KVM_ASYNC_PF`, `CONFIG_KVM_GENERIC_MEMORY_ATTRIBUTES`), and tightly coupled to KVM internal structs like `kvm_vcpu` and `kvm_dirty_ring`.
- Risk/study note: architecture-specific meaning is embedded in some generic-looking events; consumers must interpret fields in the context of enabled KVM features and arch backend.
