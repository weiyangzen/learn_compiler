# Research: sources/bpf-next/drivers/net/ethernet/sfc/selftest.c

Source group: `group-002644-fde9f5f5b6d7`
Grouped report: `Docs/researches/groups/group-002644-fde9f5f5b6d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/selftest.c`
- Purpose: implements driver self-tests split into online checks (`phy_alive`, NVRAM, interrupt delivery, event queue IRQ/DMA) and offline disruptive checks (chip tests, PHY tests, loopback modes).
- Important symbols: `IRQ_TIMEOUT`, `LOOPBACK_TIMEOUT_MS`, `struct efx_loopback_payload`, `struct efx_loopback_state`, `efx_selftest()`, `efx_test_loopbacks()`, `efx_loopback_rx_packet()`, async helpers `efx_selftest_async_*()`.
- Dependencies: heavily uses `efx->type` callbacks (`test_nvram`, `test_chip`, `monitor`, `check_mac_fault`), MCDI PHY helpers, channel iteration macros, TX enqueue path, and port reconfiguration via `__efx_reconfigure_port()`.
- Integration role: this is the execution engine behind ethtool self-test reporting; loopback RX validation relies on `efx->loopback_selftest` being visible to the RX path, and offline mode detaches/reattaches the netdev around hardware state changes.
- Risks: timing-sensitive code tolerates large IRQ latency with exponential backoff; loopback validation is strict on packet shape/length and can fail from stray packets or flush races; state publication uses barriers and shared pointers, so ordering bugs here would be hard to reproduce.
- Study notes: follow the lifecycle `efx_selftest()` -> optional detach/chip test -> PHY/loopback -> restore PHY/loopback state. The loopback path is easiest to understand by tracing `efx_iterate_state()` -> `efx_begin_loopback()` -> `efx_loopback_rx_packet()` -> `efx_end_loopback()`.
