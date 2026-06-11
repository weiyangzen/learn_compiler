# Research: sources/bpf-next/drivers/spi/spi-bitbang-txrx.h

Source group: `group-003301-eca559b1f21e`
Grouped report: `Docs/researches/groups/group-003301-eca559b1f21e_research.md`

## `sources/bpf-next/drivers/spi/spi-bitbang-txrx.h`
- Purpose: inline bit-level transmit/receive templates for software SPI masters or “shift-register-like” hardware drivers.
- Key symbols: four helpers cover big-endian vs little-endian bit order and CPHA0 vs CPHA1 timing: `bitbang_txrx_be_cpha0()`, `bitbang_txrx_be_cpha1()`, `bitbang_txrx_le_cpha0()`, `bitbang_txrx_le_cpha1()`.
- Dependencies/integration: expects the including driver to define `setsck()`, `setmosi()`, `getmiso()`, and `spidelay()`. Honors `SPI_CONTROLLER_NO_TX` / `SPI_CONTROLLER_NO_RX` flags for 3-wire or half-duplex behavior.
- Risks: correctness depends entirely on caller-supplied GPIO/MMIO primitives and timing delay quality. `getmiso()` must return only `0` or `1`; any other value corrupts words. There is no runtime validation of electrical timing or word length beyond the caller’s inputs.
- Study notes: the `oldbit` optimization avoids redundant MOSI writes, and the helpers operate on a logical word register rather than bytes, making them reusable in multiple glue drivers.
