# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/selftest.c

Source group: `group-002641-bc146a1b4646`
Grouped report: `Docs/researches/groups/group-002641-bc146a1b4646_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/selftest.c`
Implements ethtool-style self-tests for Falcon: PHY/NVRAM/alive checks, direct interrupt and event-queue interrupt tests, and disruptive offline loopback validation. The core local types are `struct ef4_loopback_payload` and `struct ef4_loopback_state`; packet generation runs through `ef4_begin_loopback`/`ef4_end_loopback`, while RX validation is in `ef4_loopback_rx_packet`. Dependencies are the PHY ops table, NIC IRQ/event test hooks, TX enqueue path, RX loopback callback in `rx.c`, and port reconfiguration under `mac_lock`. Risks are long timeout sensitivity, singleton loopback state (`efx->loopback_selftest`) preventing concurrent tests, and cleanup complexity when TX completions or loopback packets arrive late.
