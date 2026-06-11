# Research: sources/bpf-next/drivers/platform/chrome/cros_ec_spi.c

Source group: `group-003071-909df1dff46b`
Grouped report: `Docs/researches/groups/group-003071-909df1dff46b_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec_spi.c`
- Purpose: SPI transport driver for ChromeOS EC, supporting both legacy command framing and packet protocol, with timing-sensitive high-priority execution.
- Important symbols: `cros_ec_spi_receive_packet()`/`cros_ec_spi_receive_response()` scan for `EC_SPI_FRAME_START` after preamble bytes; `do_cros_ec_pkt_xfer_spi()` and `do_cros_ec_cmd_xfer_spi()` perform bus-locked transfers, verify markers/checksums, and parse response formats; `cros_ec_xfer_high_pri()` runs transfers in a FIFO-scheduled kthread worker to reduce scheduling latency; DT properties `google,cros-ec-spi-pre-delay` and `google,cros-ec-spi-msg-delay` tune CS timing.
- Dependencies/configuration: relies on `spi_sync_locked`, manual bus locking, EC SPI framing constants, and the generic protocol helper `cros_ec_prepare_tx()`. `spi->rt = true` and `sched_set_fifo()` show strong real-time bias.
- Integration role: primary physical transport for SPI-connected ECs, registering a `cros_ec_device` with bus-specific `cmd_xfer`/`pkt_xfer`.
- Risks: transport correctness depends on tight timing and marker scanning; several receive paths duplicate logic for legacy vs packet formats; invalid RX marker bytes cause `-EAGAIN` retries at upper layers; buffer limits and chunking assume max 256-byte SPI FIFO segments.
- Study notes: `terminate_request()` is important because CS deassert timing is treated as part of the protocol. The split between legacy `response[0]/[1]/checksum` parsing and packet `ec_host_response` parsing mirrors the dual-protocol support in `cros_ec_proto.c`.
