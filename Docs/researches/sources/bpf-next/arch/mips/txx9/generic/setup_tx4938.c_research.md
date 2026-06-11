# Research: sources/bpf-next/arch/mips/txx9/generic/setup_tx4938.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/txx9/generic/setup_tx4938.c`
- Purpose/integration: TX4938/TX4937 SoC setup parallel to TX4927, with extra handling for SRAM, SPI, ATA, NAND, Ethernet, dual DMA controllers, and module clock gating.
- Key symbols/deps: `tx4938_setup()`, `tx4938_machine_restart()`, `tx4938_be_handler()`, `tx4938_time_init()`, `tx4938_sio_init()`, `tx4938_spi_init()`, `tx4938_ethaddr_init()`, `tx4938_ata_init()`, `tx4938_ndfmc_init()`, `tx4938_dmac_init()`, `tx4938_sramc_init()`, and late `tx4938_stop_unused_modules()`.
- Risks/study notes: feature availability is controlled heavily by `pcfg` bits. On pure TX4938, PCIC1/ETH0/ETH1 clocks/resets are toggled explicitly based on pinmux/function selection.
