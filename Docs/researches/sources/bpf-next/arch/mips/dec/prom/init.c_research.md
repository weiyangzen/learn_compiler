# Research: sources/bpf-next/arch/mips/dec/prom/init.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/dec/prom/init.c`
Purpose: DEC PROM bootstrap entry that wires PROM callbacks, sanity-checks CPU family, installs early console, then initializes memory, machine type, and cmdline. Key symbols: `which_prom()`, PROM callback function pointers like `__rex_getsysid`, `__prom_printf`, `prom_init()`. Dependencies/integration: consumes `fw_arg0..3`, REX vs PMAX PROM vector layouts, `register_prom_console()`, `prom_meminit()`, `prom_identify_arch()`, `prom_init_cmdline()`. Risks/study: CPU mismatch paths hard-stop via `dec_machine_halt()`; PROM ABI is encoded through raw function-pointer casts from firmware vector slots.
