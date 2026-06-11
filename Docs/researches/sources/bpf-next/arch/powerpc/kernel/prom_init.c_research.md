# Research: sources/bpf-next/arch/powerpc/kernel/prom_init.c

Source group: `group-000823-18e1fed1feaa`
Grouped report: `Docs/researches/groups/group-000823-18e1fed1feaa_research.md`

## `sources/bpf-next/arch/powerpc/kernel/prom_init.c`
Purpose: pre-MMU/early boot Open Firmware client implementation. It queries and mutates the live OF tree, allocates early memory, instantiates RTAS/SML/TCE tables, fixes broken firmware trees, flattens the OF tree into an FDT, then jumps into common kernel entry.

Important symbols/configuration: `call_prom()`/`call_prom_ret()` are the only OF call sites; `prom_init()` is the top-level flow; `prom_init_mem()`, `alloc_up()`, `alloc_down()`, and `reserve_mem()` implement a bespoke early allocator; `flatten_device_tree()` builds the final FDT; `prom_send_capabilities()` negotiates pseries client architecture vectors; `prom_hold_cpus()` parks secondaries; many platform fixups patch known-bad firmware trees. `__prombss` keeps all mutable state in `.bss.prominit`, and `__NO_FORTIFY` plus local string helpers avoid pulling in external symbols.

Dependencies/integration: tightly coupled to OF client services, `enter_prom`, relocation code, secondary-hold assembly, RTAS/ultravisor/hypervisor interfaces, and the later `prom.c` readers of `/chosen` properties. `prom_init_check.sh` exists specifically to constrain this file’s link-time dependencies.

Risks: extremely high boot fragility and architecture ABI sensitivity. Memory allocation and reservation are manual; platform-specific fixups rely on hard-coded node paths and property formats; capability negotiation and secure guest flow are firmware-contract heavy; string/memory helpers intentionally reimplement libc-like routines, so subtle bugs here are boot blockers.

Study notes: the most useful reading order is `prom_init()` then `early_cmdline_parse()`, `prom_init_mem()`, `prom_instantiate_rtas()/prom_initialize_tce_table()`, `fixup_device_tree()`, `flatten_device_tree()`. The file’s main theme is “do everything that requires OF before OF is quiesced”.
