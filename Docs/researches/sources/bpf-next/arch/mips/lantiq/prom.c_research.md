# Research: sources/bpf-next/arch/mips/lantiq/prom.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lantiq/prom.c`
Purpose: common Lantiq early platform init, command-line parsing, DT handoff, and optional SMP override.

Important symbols/configuration: global `soc_info`, exported `ebu_lock`, `get_system_type()`, `ltq_soc_type()`, `prom_init_cmdline()`, `plat_mem_setup()`, and `prom_init()`. SMP special case replaces `vsmp_init_secondary()` behavior with `lantiq_init_secondary()` to enable interrupt mask bits.

Dependencies/integration: relies on SoC-specific `ltq_soc_detect()`, DT loader `get_fdt()/__dt_setup_arch()`, and MIPS firmware arguments `fw_arg0/fw_arg1`.

Risks: hard panic if no DTB is found; firmware argv parsing assumes KSEG1-accessible pointers; SMP override is conditional and narrow.

Study notes: this file is the generic entry path before family-specific `ltq_soc_init()` runs from `plat_time_init()`.
