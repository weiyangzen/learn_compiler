# Research: sources/bpf-next/arch/loongarch/kernel/setup.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/setup.c`
Purpose: high-level architecture boot setup, covering firmware args, cmdline synthesis, FDT/ACPI/EFI/platform init, memblock/resource init, crashkernel/vmcore reservation, DMI/SMBIOS parsing, and final arch setup sequence. Important symbols are `setup_arch`, `platform_init`, `arch_mem_init`, `resource_init`, `bootcmdline_init`, early param parsers (`mem`, `writecombine`), and helpers like `smbios_parse`, `fdt_setup`, `prefill_possible_map`. Dependencies span nearly every early subsystem: EFI, ACPI, memblock, NUMA, DT, SWIOTLB, DMA reservation, kexec/crash dump, CPU probe, unwind, SMP bring-up, KASAN, and jump labels. Integration role: central coordinator from early arch bootstrap into generic kernel initialization with all platform description and memory/resource state established. Risks/study notes: command-line precedence is subtle across built-in cmdline, bootloader cmdline, and FDT chosen node; memory/resource setup also backfills kernel sections into memblock if firmware omitted them, which is a critical recovery path.
