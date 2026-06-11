# Research: sources/bpf-next/arch/mips/sgi-ip32/ip32-setup.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip32/ip32-setup.c`
- Purpose: IP32 basic setup, bus-error hook registration, timer calibration, optional MAC import from firmware, and serial-console selection.
- Key symbols: `plat_time_init()`, `plat_mem_setup()`, helper `str2hexnum()` / `str2eaddr()` under `CONFIG_SGI_O2MACE_ETH`.
- Dependencies/integration: calibrates `mips_hpt_frequency` by comparing CP0 count with the CRIME master timer, sets `board_be_init = ip32_be_init`, optionally copies `ArcGetEnvironmentVariable("eaddr")` into `o2meth_eaddr`, and selects `ttyS` consoles from ARCS vars.
- Risks/study notes: the MAC parser assumes a valid firmware `eaddr` string and does not visibly check for `NULL`. Timer calibration uses a fixed 10ms wait window.
