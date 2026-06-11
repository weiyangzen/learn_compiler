# Research: sources/bpf-next/arch/arm/xen/enlighten.c

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/xen/enlighten.c`
- Main ARM Xen guest initialization/runtime file: detects Xen via DT, sets domain type/flags, maps shared info, allocates/registers per-CPU `vcpu_info`, sets up event IRQs, grant frames, reboot/poweroff hooks, wallclock sync, runstate setup, and EFI/ACPI/DT-specific boot plumbing.
- Important symbols include `xen_start_info`, `xen_domain_type`, `HYPERVISOR_shared_info`, `xen_starting_cpu`, `xen_guest_init`, and `xen_late_init`. Dependencies span Xen hypercalls, DT/ACPI, pvclock, CPU hotplug, IRQs, and optional Xen virtio; risks are boot-order sensitivity, partial-init cleanup gaps, and the split between DT and ACPI callback IRQ/grant-table discovery.
