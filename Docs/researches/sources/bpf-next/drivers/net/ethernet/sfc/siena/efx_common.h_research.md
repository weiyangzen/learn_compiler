# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/efx_common.h

Source group: `group-002644-fde9f5f5b6d7`
Grouped report: `Docs/researches/groups/group-002644-fde9f5f5b6d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/efx_common.h`
- Purpose: declarations and small helpers for the shared Siena runtime layer.
- Important symbols: DMA/EQ size constants, reset APIs, `efx_check_disabled()`, NAPI scheduling helpers, MAC/feature/MTU APIs, and exported PCI error handlers.
- Dependencies: consumed by core probe code, ethtool, interrupt/channel code, and NIC-specific backends.
- Integration role: provides the contract for the shared control plane implemented in `efx_common.c`.
- Risks/study notes: constants here define queue-size ceilings/floors used by ethtool and allocation code; `efx_schedule_channel_irq()` also writes `event_test_cpu`, which ties directly into self-test interrupt accounting.
