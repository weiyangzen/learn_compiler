# Research: sources/bpf-next/arch/mips/txx9/generic/setup.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/txx9/generic/setup.c`
- Purpose/integration: central TXx9 platform framework: board discovery, command-line preprocessing, early cache tweaks, fallback halt/reset, platform wrappers, clock registration, and a large set of shared device-registration helpers.
- Key symbols/deps: global board vector `txx9_board_vec`, `prom_init_cmdline()`, `preprocess_cmdline()`, `select_board()`, `prom_init()`, `plat_mem_setup()`, `arch_init_irq()`, `plat_time_init()`, `plat_irq_dispatch()`, plus helpers for watchdog, SPI, MAC, serial, physmap flash, NAND, GPIO LEDs, DMAC, and SRAM sysfs export.
- Risks/study notes: this file is the real integration hub. It rewrites `arcs_cmdline` by consuming TXx9-specific parameters (`board=`, `masterclk=`, `icdisable`, `dcdisable`, `toeon/off`) and then forwards the remainder.
