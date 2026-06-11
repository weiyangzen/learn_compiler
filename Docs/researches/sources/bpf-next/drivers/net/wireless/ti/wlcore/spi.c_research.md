# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/spi.c

Source group: `group-002917-42a1a3b34578`
Grouped report: `Docs/researches/groups/group-002917-42a1a3b34578_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/spi.c`
- Purpose: SPI transport glue implementing TI WSPI framing, busy-word polling, regulator power control, and platform child-device creation.
- Important symbols/configuration: WSPI command bitfield macros define on-wire transactions. `spi_ops` exposes `.read/.write/.reset/.init/.power/.set_block_size`. `SPI_AGGR_BUFFER_SIZE` and `WSPI_MAX_CHUNK_SIZE` shape transfer chunking.
- Dependencies: Linux SPI core, CRC7 helper, regulator framework, OF matching, IRQ resources, and platform-device plumbing. Raw accesses use shared buffers hanging off `struct wl1271` (`buffer_cmd`, `buffer_busyword`).
- Integration role: SPI equivalent of `sdio.c`; supplies transport/power semantics while deferring WLAN logic to the core platform device selected by family.
- Risks: busy-word polling timeout causes the function to zero the destination buffer and return success in one path, which can hide hard SPI failures from callers. ELP wakeup writes are intentionally duplicated because the first one may fail due to hardware latency.
- Study notes: WSPI init is a two-step sequence: special init frame, then extra clocks with inverted chip select; this is board/ASIC bring-up logic, not generic SPI behavior.
