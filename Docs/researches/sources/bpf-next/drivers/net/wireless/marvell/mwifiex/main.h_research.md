# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/main.h

Source group: `group-002828-6590b7c5efaf`
Grouped report: `Docs/researches/groups/group-002828-6590b7c5efaf_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/main.h`
- Purpose: central shared header for the driver’s runtime model: adapter/private structs, BSS descriptors, queues, power-save state, WMM/TDLS/reorder tables, interface callbacks, debug masks, constants, inline helpers, and exported prototypes.
- Important symbols/configuration: `struct mwifiex_private`, `struct mwifiex_adapter`, `struct mwifiex_bssdescriptor`, `struct mwifiex_if_ops`, hardware/power enums, debug mask definitions, queue thresholds (`MAX_TX_PENDING`, `HIGH_RX_PENDING`), and helper inlines like `mwifiex_get_priv()`, `mwifiex_netdev_get_priv()`, `mwifiex_is_skb_mgmt_frame()`, `mwifiex_enable_wake()`.
- Dependencies: includes Linux core/net/wireless headers plus local protocol/config headers `ioctl.h`, `fw.h`, and bus headers `pcie.h`, `usb.h`, `sdio.h`. It is the glue tying bus ops, cfg80211, firmware ABI, and per-interface state together.
- Integration role: every C file here builds on these shared structures. The adapter owns global queues, workqueues, firmware state, capabilities, and bus callbacks; the private struct owns per-interface connection/security/queue/IE state used directly by `join.c`, `ie.c`, and netdev callbacks in `main.c`.
- Risks: this header creates very tight cross-file coupling and a large mutable shared state surface. Many fields are concurrently touched from IRQ/workqueue/timer/netdev contexts, so lock discipline from the corresponding `.c` files is part of the effective API.
- Study notes: inline helpers encode important policy, not just convenience: role lookup, interface allocation, active-interface detection, TDLS status classification, and wake IRQ handling are all defined here. For repository study, this is the best map of subsystem boundaries and ownership.
