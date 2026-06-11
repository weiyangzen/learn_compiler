# Research: sources/bpf-next/drivers/base/regmap/regmap-spi-avmm.c

Source group: `group-001057-401261c34c18`
Grouped report: `Docs/researches/groups/group-001057-401261c34c18_research.md`

## `sources/bpf-next/drivers/base/regmap/regmap-spi-avmm.c`
- Purpose/integration: a complex SPI backend for Intel’s SPI-to-Avalon-MM bridge, translating regmap accesses through transaction, packet, and physical framing layers. The main pipeline is `br_trans_tx_prepare()` -> `br_pkt_phy_tx_prepare()` -> `br_do_tx()` -> `br_do_rx_and_pkt_phy_parse()` -> response parsing, wrapped by `do_reg_access()` and exposed via `regmap_spi_avmm_{write,gather_write,read}` plus init wrappers.
- Risks/study notes: protocol handling is the main hazard: escaping of packet/PHY control bytes, end-of-packet repositioning for aligned SPI words, timeout handling while consuming idle bytes, and response validation for read vs write flows all have failure modes that return `-EFAULT`/`-ETIMEDOUT`. The backend only supports 32-bit regs/values, max 256 read words and 1 write word per raw transfer, and probes only 8- or 32-bit SPI BPW.
