# Research: sources/bpf-next/arch/arm/kernel/setup.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/setup.c`
- Purpose: major ARM architecture setup path covering CPU identification, HWCAP discovery, memory/resource setup, DT/ATAGS machine selection, SMP/PSCI init, restart registration, and `/proc/cpuinfo`.
- Important symbols/config: globals like `processor_id`, `cacheid`, `elf_hwcap`, `machine_desc`; CPU setup helpers `setup_processor()`, `cacheid_init()`, `cpuid_init_hwcaps()`, `patch_aeabi_idiv()`; memory path `arm_add_memory()`, `early_mem()`, `request_standard_resources()`; main entry `setup_arch()`.
- Dependencies: broad cross-arch ARM infrastructure: proc tables, DT/ATAGS parsers, memblock, paging/KASAN, PSCI, Xen/EFI, restart handlers, SMP maps, unwind/PV fixups.
- Integration role: the central ARM bring-up file that binds machine descriptor selection to CPU/MMU/cache/SMP/reboot feature setup and exports visible machine/cpu info.
- Risks: many architecture/version/config branches; early boot ordering is critical; some failures intentionally halt forever (`lookup_processor()`, `dump_machine_table()`).
- Study notes: HWCAP exposure is corrected post-detection for CPU quirks; `setup_arch()` chooses PSCI SMP ops only if platform code did not already install SMP operations.
