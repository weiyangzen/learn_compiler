# Research: sources/bpf-next/arch/powerpc/platforms/powernv/vas-debug.c

Source group: `group-000848-744185310d6d`
Grouped report: `Docs/researches/groups/group-000848-744185310d6d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/vas-debug.c`
Purpose: debugfs support for VAS instances/windows, exposing summary info and raw HVWC register dumps. Important symbols are `vas_init_dbgdir()`, `vas_instance_init_dbgdir()`, `vas_window_init_dbgdir()`, `info_show()`, and `hvwc_show()`.

Dependencies/integration: depends on global `vas_mutex`, `read_hvwc_reg()`, and `struct pnv_vas_window` lifetime rules from the main VAS code. Risk is mostly observability-related: debugfs readers race window teardown unless the `hvwc_map` nulling convention is respected exactly.
