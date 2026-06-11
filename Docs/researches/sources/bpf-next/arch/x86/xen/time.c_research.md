# Research: sources/bpf-next/arch/x86/xen/time.c

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/x86/xen/time.c`
Purpose: Xen timekeeping implementation: clocksource, clockevent, wallclock sync, pvclock/VDSO support, and HVM/PV time-op installation.
Key pieces: `xen_clocksource`; timer backends `xen_timerop_clockevent` vs `xen_vcpuop_clockevent`; suspend support for registered vcpu time area; pvclock-to-hypervisor wallclock notifier; HVM setup in `xen_hvm_init_time_ops()`.
Integration/risk/study: depends on Xen shared `vcpu_info`, vcpu/platform hypercalls, pvclock helpers, and clockevents core; main subtleties are rating selection vs TSC safety, deferred HVM init when `xen_vcpu` is unavailable, and secondary time-info registration for VDSO fast paths.
