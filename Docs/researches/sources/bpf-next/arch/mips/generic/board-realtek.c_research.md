# Research: sources/bpf-next/arch/mips/generic/board-realtek.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/generic/board-realtek.c`
Purpose: generic-machine FDT fixup for Realtek RTL9302 that imports initrd info from firmware environment. Key symbols: `realtek_add_initrd()`, `realtek_fdt_fixups[]`, `realtek_fixup_fdt()`, `realtek_of_match[]`, `MIPS_MACHINE(realtek)`. Dependencies/integration: uses generic `fw_init_cmdline()` and `apply_mips_fdt_fixups()`, mutating `/chosen` with `linux,initrd-start/end`. Risks/study: fixed 16KB scratch DT buffer may constrain future fixups; only `u32` initrd properties are written.
