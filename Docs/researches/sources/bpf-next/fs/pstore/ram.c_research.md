# Research: sources/bpf-next/fs/pstore/ram.c

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/pstore/ram.c`
- Purpose: implements the `ramoops` pstore backend using reserved RAM split into persistent RAM zones for dmesg, console, ftrace, and pmsg.
- Important symbols: module params for region geometry (`mem_address`, `mem_size`, `record_size`, `console_size`, `ftrace_size`, `pmsg_size`, `ecc`, `max_reason`); `struct ramoops_context`; backend ops `ramoops_pstore_read/write/write_user/erase`; probe/init helpers `ramoops_parse_dt()`, `ramoops_init_przs()`, `ramoops_init_prz()`, `ramoops_probe()`.
- Dependencies/config: depends on platform device / DT data, `persistent_ram_*` helpers from `ram_core.c`, pstore core APIs, and optional per-CPU ftrace behavior.
- Integration role: concrete crash-log backend that registers a populated `struct pstore_info` with the pstore core, sourcing records from reserved RAM that survives reboot.
- Risks: record layout depends on custom header `"====<sec>.<usec>-<C|D>\n"` for dmesg; invalid/missing headers cause stored dumps to be zapped; region sizing is fragile and rounded down to powers of two, which can silently shrink requested capacity.
- Study notes: understand this as two layers: geometry/setup of PRZs at probe time, then pstore callbacks that translate PRZ contents into `pstore_record` objects.
