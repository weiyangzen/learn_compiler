# Research: sources/bpf-next/arch/alpha/kernel/process.c

Source group: `group-000678-a82547cd5dbd`
Grouped report: `Docs/researches/groups/group-000678-a82547cd5dbd_research.md`

## `sources/bpf-next/arch/alpha/kernel/process.c`
Purpose: Alpha process/thread lifecycle support, shutdown/restart/halt flow, register dumping, thread startup/copy, and ELF core register export.
Important symbols: `machine_restart`, `machine_halt`, `machine_power_off`, `common_shutdown_1`, `start_thread`, `flush_thread`, `copy_thread`, `dump_elf_thread`, `__get_wchan`.
Dependencies/integration: touches HWRPB per-CPU flags, SRM teardown/restore (`pci_restore_srm_config`, `srm_paging_stop`, `set_hae`), Alpha FPU/TLS state, and low-level fork return stubs.
Risks/study notes: shutdown behavior differs sharply between SRM and non-SRM boot paths; `copy_thread` preserves Alpha/OSF-specific fork return conventions through `r20`; `__get_wchan` relies on stack-layout assumptions documented in comments.
