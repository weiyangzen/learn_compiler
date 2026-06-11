# Research: sources/bpf-next/arch/sparc/kernel/prom_32.c

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/prom_32.c`
- Purpose: SPARC32 Open Firmware helpers for early allocation, device-node path component construction, and console discovery.
- Important symbols: `prom_early_alloc()`, `build_path_component()`, `of_console_init()`, path helpers for `sbus`, `pci`, `ebus`, `ambapp`, and platform-default naming.
- Key behavior: derives Open Firmware-style `name@...` path segments from `reg`/`interrupts` properties; console init handles `PROM_V0`, `PROM_V2`, and `PROM_V3` separately and exports `of_console_device`, `of_console_path`, and `of_console_options`.
- Dependencies/integration: uses memblock, `romvec`/PROM callbacks, `of_*` tree walkers, and SPARC PROM globals such as `prom_vers`, `prom_lock`, and `restore_current()`.
- Risks/study notes: many paths hard-stop with `prom_halt()` on malformed firmware data; fixed local/path buffer sizes are assumed sufficient; `of_fill_in_cpu_data()` and `irq_trans_init()` are stubs here.
