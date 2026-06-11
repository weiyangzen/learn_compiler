# Research: sources/bpf-next/arch/sparc/kernel/setup_32.c

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/setup_32.c`
- Purpose: SPARC32 early boot, command-line parsing, runtime code patching, architecture setup, and topology registration.
- Important symbols: `prom_sync_me()`, `prom_early_console`, `boot_flags_init()`, `per_cpu_patch()`, `leon_patch()`, `sparc32_start_kernel()`, `setup_arch()`, `sun_do_break()`, `topology_init()`.
- Key behavior: detects CPU model from PROM strings, optionally patches instructions for `sun4d`/`leon`, parses `-d/-h/-p` and `mem=`, installs a PROM sync hook, initializes MMU and paging, and registers CPUs for `/proc/cpuinfo` consistency.
- Dependencies/integration: tied to PROM bootargs, trap table symbols, MMU setup, IDPROM, memory bank discovery, KADB hooks, and CPU patch tables emitted elsewhere.
- Risks/study notes: runtime self-modifying code is central here; `prom_sync_me()` is marked broken; boot parsing is manual and permissive; much of the logic assumes legacy firmware/device globals rather than modern discovery abstractions.
