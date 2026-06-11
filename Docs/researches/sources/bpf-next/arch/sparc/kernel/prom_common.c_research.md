# Research: sources/bpf-next/arch/sparc/kernel/prom_common.c

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/prom_common.c`
- Purpose: common PROM/Open Firmware glue shared by 32-bit and 64-bit SPARC.
- Important symbols: exported globals `of_console_device`, `of_console_path`, `of_console_options`; helpers `of_getintprop_default()`, `of_set_property()`, `of_find_in_proplist()`, `prom_build_devicetree()`.
- Key behavior: wraps SPARC PROM property enumeration quirks in `prom_common_nextprop()`, builds the PDT device tree with `of_pdt_build_devicetree()`, and initializes the console immediately after tree creation.
- Dependencies/integration: bridges Linux OF/PDT infrastructure with firmware callbacks like `prom_nextprop`, `prom_getproperty`, and `prom_getchild`.
- Risks/study notes: `of_set_property()` only updates an existing property and leaves a `procfs` update TODO; SPARC32 vs SPARC64 `prom_nextprop()` semantics differ, hence the explicit quirk handler.
