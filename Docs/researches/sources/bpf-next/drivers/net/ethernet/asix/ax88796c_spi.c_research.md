# Research: sources/bpf-next/drivers/net/ethernet/asix/ax88796c_spi.c

Source group: `group-002395-eb3be5e59b59`
Grouped report: `Docs/researches/groups/group-002395-eb3be5e59b59_research.md`

## `sources/bpf-next/drivers/net/ethernet/asix/ax88796c_spi.c`
- Purpose: low-level SPI transport helpers for AX88796C register, status, RX queue, TX queue, and wakeup commands.
- Important symbols: `ax88796c_rx_cmd_buf`, `ax88796c_tx_cmd_buf`, `axspi_read_rxq()`, `axspi_write_txq()`, `axspi_read_reg()`, `axspi_write_reg()`, `axspi_read_status()`, `axspi_wakeup()`.
- Dependencies: Linux SPI core and `struct axspi_data` from `ax88796c_spi.h`.
- Integration role: backs the inline `AX_READ`/`AX_WRITE` macros used throughout the driver and encapsulates the compressed-vs-uncompressed SPI framing differences.
- Risks/study notes: `axspi_read_rxq()` appends transfers onto `ax_spi->rx_msg`, but no reinitialization is visible inside this function; correctness depends on caller-side message lifecycle being exactly right; register-read failure returns `0xFFFF`, so upper layers must treat that as transport failure, not valid data.
