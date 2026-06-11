# Research: sources/bpf-next/drivers/input/touchscreen/raspberrypi-ts.c

Source group: `group-002036-39df35ddf501`
Grouped report: `Docs/researches/groups/group-002036-39df35ddf501_research.md`

## `sources/bpf-next/drivers/input/touchscreen/raspberrypi-ts.c`
- Purpose: platform touchscreen driver that polls a GPU/firmware-owned DMA buffer and reports multitouch events into the input subsystem.
- Key symbols/config: `struct rpi_ts_regs` mirrors the firmware register layout; `RPI_TS_NPOINTS_REG_INVALIDATE` is the host/firmware handshake sentinel; `rpi_ts_poll()` decodes 12-bit X/Y, 4-bit touch IDs, and tracks releases via `known_ids`.
- Dependencies/integration: depends on Raspberry Pi firmware mailbox API (`devm_rpi_firmware_get`, `rpi_firmware_property`), coherent DMA, `input_mt_*`, and DT match `"raspberrypi,firmware-ts"`.
- Risks/study notes: firmware interface is implicit and tightly ABI-coupled to `struct rpi_ts_regs`; `touchbuf` truncates `dma_addr_t` to `u32`; polling at 17 ms trades latency for simplicity and can miss transient states if firmware/update cadence changes.
