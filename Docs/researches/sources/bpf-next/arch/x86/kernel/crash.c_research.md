# Research: sources/bpf-next/arch/x86/kernel/crash.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/crash.c`
Holds x86 crash-kexec shutdown and crash dump ELF/memmap construction, with extra hotplug update support. Important areas are CPU shootdown (`crash_smp_send_stop()`, `kdump_nmi_shootdown_cpus()`), machine shutdown in `native_machine_crash_shutdown()`, ELF header assembly (`prepare_elf_headers()`), crash-kernel memmap building, and `arch_crash_handle_hotplug_event()` for in-place `elfcorehdr` refresh. Dependencies include APIC/NMI/ioapic/HPET shutdown, Intel PT stop, SEV and guest encryption callbacks, resource walking over RAM and iomem descriptors, and kexec image/segment APIs. Integration role is the arch backend for crash dumping and crash hotplug; risks are extreme-context execution constraints, careful exclusion of crashkernel/elf header/CMA ranges, and in-place mutation of live crash image buffers. Study note: this file mixes panic-path logic and normal kexec-file preparation, so keep those two lifetimes distinct.
