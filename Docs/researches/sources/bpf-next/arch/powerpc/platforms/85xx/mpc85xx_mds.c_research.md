# Research: sources/bpf-next/arch/powerpc/platforms/85xx/mpc85xx_mds.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/85xx/mpc85xx_mds.c`
- Purpose/role: complex board support for MPC8568/8569/P1021 MDS, especially QE/UCC PHY reset and PHY errata fixups.
- Key symbols/deps: PHY fixup callbacks `mpc8568_fixup_125_clock()` and `mpc8568_mds_phy_fixups()`, `mpc85xx_mds_reset_ucc_phys()`, `mpc85xx_mds_qe_init()`, PMUXCR QE pinmux programming, `board_fixups()`.
- Risks/study notes: one of the more stateful board files; behavior depends on machine subtype, PHYLIB being built-in, QE support, BCSR layout, and manual DT scans for MDIO buses.
