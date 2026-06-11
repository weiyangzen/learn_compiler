# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/efx.h

Source group: `group-002644-fde9f5f5b6d7`
Grouped report: `Docs/researches/groups/group-002644-fde9f5f5b6d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/efx.h`
- Purpose: public Siena driver interface for TX/RX helpers, filter wrappers, IRQ moderation APIs, MTD hooks, XDP TX, and small state helpers.
- Important symbols: `efx_enqueue_skb()` via `INDIRECT_CALL_1`, queue size bounds `EFX_RXQ_MIN_ENT`, `EFX_TXQ_MIN_ENT`, `EFX_TXQ_MAX_ENT`, filter wrapper inlines, device attach/detach helpers.
- Dependencies: depends on `efx_nic_type` callback table semantics and many shared struct definitions from `net_driver.h`/`filter.h`.
- Integration role: thin abstraction layer used across the Siena codebase so callers do not open-code callback dispatch or common safety checks.
- Risks/study notes: several helpers encode policy, not just plumbing, especially queue size formulas and `efx_device_detach_sync()`. `INDIRECT_CALL_1` means TX enqueue may resolve differently by NIC type.
