# Research: sources/bpf-next/arch/m68k/kernel/setup_no.c

Source group: `group-000762-c63764dfe7fb`
Grouped report: `Docs/researches/groups/group-000762-c63764dfe7fb_research.md`

## `sources/bpf-next/arch/m68k/kernel/setup_no.c`
- Non-MMU/uClinux setup: derives RAM bounds from linker symbols, calls `config_BSP()`, imports U-Boot args, sets memblock ranges, handles initrd reserve, initializes paging, and publishes basic CPU info.
- Important symbols: exported `memory_start`, `memory_end`, `command_line`, `mach_sched_init`, `mach_reset`, `mach_halt`, `cpuinfo_op`.
- Integration/risk/study notes: much flatter than MMU setup; behavior depends on board support package hooks and linker-provided `_ramstart/_ramend/_rambase`. Good contrast file for MMU-vs-nommu boot flow.
