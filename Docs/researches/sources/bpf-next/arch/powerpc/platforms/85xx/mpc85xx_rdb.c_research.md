# Research: sources/bpf-next/arch/powerpc/platforms/85xx/mpc85xx_rdb.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/85xx/mpc85xx_rdb.c`
- Purpose/role: shared machine support for multiple P102x/P1024/P1025 RDB-family boards.
- Key symbols/deps: `mpc85xx_rdb_setup_arch()`, `mpc85xx_qe_par_io_init()`, conditional PMUXCR QE muxing for `machine_is(p1025_rdb)`, many `machine_arch_initcall()` registrations.
- Risks/study notes: broad board aggregation reduces duplication but increases reliance on DT and `machine_is()` checks; QE pinmux is only applied for the P1025 path.
