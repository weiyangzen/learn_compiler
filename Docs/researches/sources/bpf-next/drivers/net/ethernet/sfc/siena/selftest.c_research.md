# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/selftest.c

Source group: `group-002648-e15d61ea3732`
Grouped report: `Docs/researches/groups/group-002648-e15d61ea3732_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/selftest.c`
Implements Siena self-tests for ethtool-style online and offline diagnostics. The file covers PHY-alive/NVRAM/interrupt/event-queue tests, disruptive chip/PHY tests, and MAC/PHY loopback using `struct efx_loopback_payload` and `struct efx_loopback_state`; the top-level entry is `efx_siena_selftest()`, with async IRQ checking via `efx_siena_selftest_async_*()`. It depends on NIC type ops (`test_nvram`, `test_chip`, `monitor`, `check_mac_fault`), MCDI PHY helpers, event/IRQ test hooks, and the TX path via `efx_enqueue_skb()`. Main risks are timing sensitivity (`IRQ_TIMEOUT`, `LOOPBACK_TIMEOUT_MS`), single-test global state through `efx->loopback_selftest`, and concurrency reliance on `flush` flags plus memory barriers; failures use `BUG_ON` in a few places, so misuse is not recoverable.
