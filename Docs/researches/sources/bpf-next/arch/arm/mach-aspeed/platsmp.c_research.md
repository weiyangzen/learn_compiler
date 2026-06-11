# Research: sources/bpf-next/arch/arm/mach-aspeed/platsmp.c

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/mach-aspeed/platsmp.c`
Implements AST2600/G6 secondary boot using a DT-mapped `"aspeed,ast2600-smpmem"` mailbox. `aspeed_g6_smp_prepare_cpus()` stores a sentinel `0xBADABABA`; `aspeed_g6_boot_secondary()` writes zero then `__pa_symbol(secondary_startup_arm)` to `BOOT_ADDR`, writes a signature with CPU ID to `BOOT_SIG`, does `dsb_sev()`, and unmaps. Integration is via `CPU_METHOD_OF_DECLARE`; risks include per-boot remapping overhead, error message typo (`"secboot device node found!!"` on failure), and reliance on firmware/ROM observing the mailbox protocol.
