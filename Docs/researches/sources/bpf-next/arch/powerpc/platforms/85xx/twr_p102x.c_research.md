# Research: sources/bpf-next/arch/powerpc/platforms/85xx/twr_p102x.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/85xx/twr_p102x.c`
- Purpose/role: TWR-P1025 board support with QE pinmux/CPLD routing when QE-based Ethernet or serial is enabled.
- Key symbols/deps: `twr_p1025_setup_arch()`, `mpc85xx_qe_par_io_init()`, PMUXCR `MPC85xx_PMUXCR_QE(n)`, `par_io_config_pin()`/`par_io_data_set()`.
- Risks/study notes: mixed build-time and machine-time gating means QE-related muxing only happens under specific configs; board routing to QE is partly done by driving a CPLD pin low.
