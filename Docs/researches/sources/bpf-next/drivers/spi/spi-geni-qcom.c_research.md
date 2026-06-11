# Research: sources/bpf-next/drivers/spi/spi-geni-qcom.c

Source group: `group-003304-40be8ad5162d`
Grouped report: `Docs/researches/groups/group-003304-40be8ad5162d_research.md`

## `sources/bpf-next/drivers/spi/spi-geni-qcom.c`
- Purpose: Qualcomm GENI/QUP SPI controller driver supporting host and target mode, with three transfer paths: SE FIFO, SE DMA, and GPI DMA.
- Important symbols/config: `struct spi_geni_master` holds GENI state, cached mode/CS/clock parameters, DMA channels, and timeout completions. `spi_geni_init()` selects protocol/mode and firmware path, `setup_se_xfer()` programs SE transfers, `setup_gsi_xfer()` builds GPI DMA descriptors, and `geni_spi_isr()` finalizes FIFO/DMA work. Runtime/system PM use OPP + ICC bandwidth voting.
- Dependencies/integration: built on `geni-se` helpers, DMAEngine/QCOM GPI DMA, OPP, runtime PM, interconnect bandwidth APIs, and the SPI core callbacks (`prepare_message`, `transfer_one`, `handle_err`, `target_abort`).
- Risks: timeout recovery is intricate and stateful (`abort_failed`, cancel/abort/reset completions); multi-entry SGs force FIFO fallback; non-byte-aligned word lengths rely on `get_xfer_len_in_words()` and packing setup being exact or transfers can complete “prematurely”; mode changes and IRQ ordering are lock-sensitive.
- Study notes: good reference for mixed FIFO/DMA SPI implementations, explicit chipselect demux programming, and how Linux SPI host drivers gate future transfers after incomplete aborts.
