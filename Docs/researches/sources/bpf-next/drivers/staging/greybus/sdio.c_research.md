# Research: sources/bpf-next/drivers/staging/greybus/sdio.c

Source group: `group-003318-d5c8a114359b`
Grouped report: `Docs/researches/groups/group-003318-d5c8a114359b_research.md`

## `sources/bpf-next/drivers/staging/greybus/sdio.c`
- Purpose: Greybus SDIO bridge implementing `mmc_host_ops` so Linux MMC requests are serialized over a Greybus connection.
- Key symbols: `struct gb_sdio_host` carries Greybus/MMC state, event queueing, transfer cancellation, and runtime-PM context; `gb_sdio_get_caps()` maps Greybus capability/OCR/frequency data into `mmc_host`; `gb_sdio_command()` and `gb_sdio_transfer()` translate MMC command/data phases into Greybus `COMMAND`/`TRANSFER` operations.
- Dependencies/integration: depends on Greybus core (`gb_connection_*`, `gb_operation_*`), `gbphy` runtime PM, and Linux MMC core (`mmc_add_host`, `mmc_request_done`, `mmc_detect_change`); probe allocates an MMC host, enables the Greybus connection, then registers the host.
- Risks/study notes: transfer splitting is constrained by Greybus payload size and assumes block-aligned chunks; cancellation is only via `MMC_STOP_TRANSMISSION` plus `xfer_stop`; unsolicited events received before probe completion are queued in `queued_events`; `gb_mmc_switch_voltage()` is a stub returning success, so voltage-switch handling is effectively unimplemented here.
