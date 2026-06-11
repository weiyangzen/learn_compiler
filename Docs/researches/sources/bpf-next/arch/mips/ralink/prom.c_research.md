# Research: sources/bpf-next/arch/mips/ralink/prom.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/ralink/prom.c`
- Purpose: firmware-facing PROM entry point for Ralink MIPS boards. It initializes SoC identity and reconstructs the kernel command line from firmware argv.
- Key symbols: global `struct ralink_soc_info soc_info`, exported `enum ralink_soc_type ralink_soc`, `get_system_type()`, `prom_init_cmdline()`, `prom_init()`.
- Dependencies/integration: `prom_init()` calls SoC-specific `prom_soc_init(&soc_info)` supplied by one of the Ralink SoC files, then appends firmware arguments into `arcs_cmdline` using `fw_arg0..3`, `KSEG1ADDR`, and `CPHYSADDR`.
- Risks/study notes: command-line parsing trusts firmware-provided argc/argv layout and only lightly validates pointers. `soc_info.sys_type` must be filled before `get_system_type()` becomes useful.
