# Research: sources/bpf-next/arch/x86/kernel/setup.c

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/setup.c`
- Purpose: the main x86 `setup_arch()` implementation plus related early-boot helpers for boot params, memblock reservations, initrd relocation, EFI/setup-data parsing, crashkernel reservation, kernel resource registration, and early platform bring-up.
- Important symbols/config: global `boot_params`, `boot_cpu_data`, `_brk_start/_brk_end`, sysctl table, `extend_brk()`, `parse_boot_params()`, `parse_setup_data()`, `early_reserve_memory()`, `reserve_initrd()`, `setup_kernel_resources()`, `x86_configure_nx()`, `setup_arch()`. Many config gates: EFI, IMA, KEXEC_HANDOVER, INITRD, DMI, OHCI1394 DMA, BIOS corruption checks, KASAN, VT, etc.
- Dependencies/integration: orchestrates nearly every early x86 subsystem: E820, memblock, EFI, ACPI, APIC, hypervisor detection, ROM probing, paging/KASLR, crashkernel, real-mode trampoline reservation, NUMA/SMP setup, vsyscall, MCE, console/resource registration, and panic-time kernel-offset dumping.
- Risks: ordering is the whole file. Many helpers exist specifically because a reservation/probe must happen before memblock is opened up, before EFI exits boot services, before page tables stabilize, or before a later subsystem consumes the data.
- Study notes: the best way to read it is as a staged pipeline: early reservations and boot-parameter ingestion, memory-map finalization, page-table/memblock setup, then platform/CPU/device initialization.
