# Research: sources/bpf-next/arch/powerpc/platforms/52xx/mpc52xx_common.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/52xx/mpc52xx_common.c`
Purpose: shared MPC52xx support for XLB arbiter setup, common device mappings, platform population, PSC clock divider programming, watchdog-based restart, and AC97 GPIO reset. Important symbols: persistent mappings `mpc52xx_wdt`, `mpc52xx_cdm`, `simple_gpio`, `wkup_gpio`; helpers `mpc5200_setup_xlb_arbiter()`, `mpc52xx_declare_of_platform_devices()`, `mpc52xx_map_common_devices()`, exported `mpc52xx_set_psc_clkdiv()`, `mpc52xx_restart()`, and exported `mpc5200_psc_ac97_gpio_reset()`. Dependencies are OF mapping, shared register structs, spinlocks, and watchdog/GPIO semantics. Integration role: this is the central utility layer consumed by board files and peripheral code across the 52xx family. Risks/study notes: restart depends on having mapped a GPT node with `has-wdt`; if absent, reset degenerates into an infinite loop after logging.
