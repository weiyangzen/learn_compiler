# Research: sources/bpf-next/arch/powerpc/platforms/83xx/misc.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/83xx/misc.c`
Purpose: common 83xx SoC support for restart/timebase enable, IPIC init, OF platform population, PCI bridge discovery, BAT mapping of IMMR, and watchdog-machine-check handling. Important symbols: `mpc83xx_restart_init()`/`mpc83xx_restart()`, `mpc83xx_time_init()`, `mpc83xx_ipic_init_IRQ()`, `mpc83xx_declare_of_platform_devices()`, optional `mpc83xx_setup_pci()`, `mpc83xx_setup_arch()`, and `machine_check_83xx()`. Dependencies include IMMR base helpers, IPIC, fixmap/BAT APIs, OF platform probing, and FSL PCI bridge code. Integration role: this is the shared foundation all 83xx board files use. Risks/study notes: restart depends on a fixed IMMR reset register window; `mpc83xx_setup_arch()` chooses 1M vs 2M BAT coverage based on IMMR alignment, which is subtle but important for mapping correctness.
