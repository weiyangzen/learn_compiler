# Research: sources/bpf-next/drivers/mfd/intel-m10-bmc-spi.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/intel-m10-bmc-spi.c`
Purpose: SPI transport for MAX10 BMC on N3000/D5005/N5010 families.  
Important symbols/configuration: regmap windowing over SPI AVMM, legacy-version rejection in `check_m10bmc_version()`, shared CSR map `m10bmc_n3000_csr_map`, and three platform descriptors selecting different MFD child sets and handshake ranges.  
Dependencies/integration: uses `devm_regmap_init_spi_avmm()`, shared core `m10bmc_dev_init()`, and `spi_device_id.driver_data` to choose the platform info.  
Risks/study notes: hardware detection is intentionally narrow and will reject older BMCs; handshake-range configuration materially changes secure-update access behavior.
