# Research: sources/bpf-next/arch/arm64/kernel/setup.c

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/setup.c`
Purpose: core arm64 boot setup after kernel entry. Important symbols: `boot_args`, `__fdt_pointer`, `mmu_enabled_at_boot`, `smp_setup_processor_id()`, `smp_build_mpidr_hash()`, `setup_machine_fdt()`, `request_standard_resources()`, `setup_arch()`, and panic/MMU checks. Dependencies: FDT/ACPI/EFI/memblock/paging/KASAN/PSCI/Xen/RSI subsystems plus SCS init and CPU ops. Integration: establishes machine description, memory/resource maps, CPU topology hashing, firmware interfaces, and early architecture invariants before SMP bring-up. Risks/study notes: the DTB validation path is intentionally nonrecoverable this early; `dynamic_scs_init()` happens before general runtime, and warnings around x1-x3/MMU-at-boot enforce boot protocol assumptions.
