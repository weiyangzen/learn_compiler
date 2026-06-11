# Research: sources/bpf-next/arch/powerpc/platforms/83xx/mpc830x_rdb.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/83xx/mpc830x_rdb.c`
Purpose: board file for MPC8308 RDB/P1M-class systems. Important symbols: `mpc830x_rdb_setup_arch()` calling generic 83xx setup plus `mpc831x_usb_cfg()`, compatibility list `board[]`, and standard machine definition. Dependencies are common 83xx platform code, FSL PCI, and IPIC. Integration role: thin wrapper for DT-selected 830x boards. Study note: despite being 830x, it reuses the 831x USB configuration helper.
