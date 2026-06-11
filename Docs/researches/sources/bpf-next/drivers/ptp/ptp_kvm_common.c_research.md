# Research: sources/bpf-next/drivers/ptp/ptp_kvm_common.c

Source group: `group-003114-781d9e508c8a`
Grouped report: `Docs/researches/groups/group-003114-781d9e508c8a_research.md`

## `sources/bpf-next/drivers/ptp/ptp_kvm_common.c`
- Purpose: common guest-side PTP clock driver for KVM, registering a read-only PHC named `"KVM virtual PTP"`.
- Important symbols/config: `struct kvm_ptp_clock`, `ptp_kvm_get_time_fn()` for `get_device_system_crosststamp()`, and `ptp_kvm_caps` with all adjustment/set operations returning `-EOPNOTSUPP`.
- Dependencies: architecture hooks from `linux/ptp_kvm.h`, PTP core registration, system/device crosststamp helpers, and KVM paravirt headers.
- Integration role: module init calls `kvm_arch_ptp_init()`, installs static capability table, registers the clock, and exposes cross-timestamping through `getcrosststamp`.
- Risks: global spinlock serializes all accesses; the clock is strictly read-only; error handling assumes arch hooks return stable cycle/time pairs while preemption is disabled.
- Study notes: `ptp_kvm_gettime()` and `ptp_kvm_getcrosststamp()` are separate because plain time reads only need `kvm_arch_ptp_get_clock()`, while correlated reads route through the crosststamp framework.
