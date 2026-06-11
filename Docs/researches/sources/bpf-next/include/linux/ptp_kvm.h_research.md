# Research: sources/bpf-next/include/linux/ptp_kvm.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/ptp_kvm.h`
Purpose: KVM virtual PTP clock arch hooks. It declares init/exit plus `kvm_arch_ptp_get_clock()` and `kvm_arch_ptp_get_crosststamp()`. Integration is tight to KVM and clocksource IDs; study note is that no config stubs are provided here, so inclusion likely assumes arch/provider support elsewhere.
