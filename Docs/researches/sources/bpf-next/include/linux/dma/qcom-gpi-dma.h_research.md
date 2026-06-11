# Research: sources/bpf-next/include/linux/dma/qcom-gpi-dma.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma/qcom-gpi-dma.h`
Purpose: peripheral-specific config payloads for Qualcomm GPI DMA SPI and I2C transfers.

Important symbols: `enum spi_transfer_cmd`, `struct gpi_spi_config`, `enum i2c_op`, and `struct gpi_i2c_config`. Dependencies are basic integer and boolean types.

Integration role: clients package protocol-level knobs such as clocking, packing, duplex/read/write mode, chip select, receive lengths, and multi-message state into structs likely consumed by a DMAEngine slave config path. Risks: many fields are plain integers/bytes with no local validation or explicit units, so misuse is easy.

Study notes: the structs are effectively transport descriptors for protocol-aware DMA engines.
