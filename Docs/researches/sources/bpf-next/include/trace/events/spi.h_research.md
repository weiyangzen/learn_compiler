# Research: sources/bpf-next/include/trace/events/spi.h

Source group: `group-003859-89e195dde62e`
Grouped report: `Docs/researches/groups/group-003859-89e195dde62e_research.md`

## `sources/bpf-next/include/trace/events/spi.h`
- Purpose: general SPI controller/device/message/transfer tracing for setup, chip-select changes, message lifecycle, and per-transfer byte snapshots.
- Important symbols/configuration: event classes `spi_controller`, `spi_message`, and `spi_transfer`; helper macros `spi_valid_txbuf`/`spi_valid_rxbuf` suppress dummy controller buffers; transfer events copy up to 64 bytes of valid TX/RX payload.
- Dependencies/integration/risk/study notes: depends on SPI core structs and chipselect helpers. Visible issue: the include guard closes with `#endif /* _TRACE_POWER_H */`, which is just a mislabeled comment, not a functional bug. Study the message vs transfer layers separately: one traces queueing/completion, the other actual data segments.
