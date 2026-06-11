# Research: sources/bpf-next/drivers/net/ethernet/intel/e1000/e1000_param.c

Source group: `group-002479-6aea4bb23a9b`
Grouped report: `Docs/researches/groups/group-002479-6aea4bb23a9b_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/e1000/e1000_param.c`
**Purpose:** Module parameter definition and validation for the legacy `e1000` driver. It translates per-board arrays of integers into sanitized adapter settings.

**Important symbols/configuration:**
- `E1000_PARAM(...)` macro defines per-NIC module parameter arrays such as `TxDescriptors`, `RxDescriptors`, `Speed`, `Duplex`, `AutoNeg`, `FlowControl`, interrupt delay settings, `InterruptThrottleRate`, and `SmartPowerDownEnable`.
- `struct e1000_option` plus `e1000_validate_option()` implement shared validation for enable/range/list options.
- `e1000_check_options()` applies validated settings into `adapter`, ring counts, and `hw` fields.
- Media-specific validation lives in `e1000_check_fiber_options()` and `e1000_check_copper_options()`.

**Dependencies:** Uses `e1000.h` types/constants and driver logging helpers. It mutates `adapter->tx_ring`, `adapter->rx_ring`, `adapter->hw`, and interrupt tuning fields consumed later by `e1000_main.c`.

**Integration role:** Early software configuration stage called from probe. It determines descriptor counts, checksum behavior, link policy, autoneg advertisement, interrupt moderation, and PHY power policy before runtime bring-up.

**Risks:**
- Parameter semantics are stateful and interdependent, especially `Speed`/`Duplex`/`AutoNeg`/MDI-X validation.
- `InterruptThrottleRate` overloads special values `1`, `3`, and `4` into dynamic modes while rewriting `adapter->itr`.
- Descriptor counts are aligned to required multiples after validation; consumers must expect post-adjusted values rather than raw user input.
- Fiber/copper handling differs sharply; invalid combinations are silently coerced to defaults or ignored.

**Study notes:**
- This file explains many runtime defaults seen later in `e1000_main.c`.
- Trace which fields are copied directly to hardware state versus deferred until reset/link setup.
