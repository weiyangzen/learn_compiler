# Research: sources/bpf-next/virt/kvm/Kconfig

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/virt/kvm/Kconfig`
Common KVM capability/configuration symbols shared across architectures. Important items are the capability flags around async PF, dirty ring modes, IRQ routing/bypass, guest memfd, PM notifier, MMIO, and compat support; the main study point is how arch code selects these feature gates.
