# Research: sources/bpf-next/arch/mips/txx9/generic/setup_tx4927.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/txx9/generic/setup_tx4927.c`
- Purpose/integration: TX4927 SoC setup: watchdog/reset, bus-error reporting, clock derivation, SDRAM/EBUS resource publication, timer/PIO init, and shared peripheral wrappers.
- Key symbols/deps: `tx4927_wdr_init()`, `tx4927_machine_restart()`, `tx4927_be_handler()`, `tx4927_setup()`, `tx4927_time_init()`, `tx4927_sio_init()`, `tx4927_mtd_init()`, `tx4927_dmac_init()`, `tx4927_aclc_init()`, and late `tx4927_stop_unused_modules()`.
- Risks/study notes: clock calculations depend on `CCFG_DIVMODE`; if `txx9_master_clock` is absent the code assumes a default CPU clock of 200MHz. Restart is watchdog-based with an external-then-internal fallback path.
