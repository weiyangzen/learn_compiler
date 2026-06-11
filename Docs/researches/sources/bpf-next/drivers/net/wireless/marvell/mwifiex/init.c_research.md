# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/init.c

Source group: `group-002828-6590b7c5efaf`
Grouped report: `Docs/researches/groups/group-002828-6590b7c5efaf_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/init.c`
- Purpose: adapter/private initialization, firmware download orchestration, lock/list setup, sleep-confirm buffer creation, and shutdown-time cleanup helpers.
- Important symbols/configuration: `mwifiex_init_priv()`, `mwifiex_allocate_adapter()`, `mwifiex_init_adapter()`, `mwifiex_init_lock_list()`, `mwifiex_init_fw()`, `mwifiex_dnld_fw()`, `wakeup_timer_fn()`, and `fw_dump_work()`.
- Dependencies: uses constants and structs from `fw.h` (`INTF_HEADER_LEN`, `MWIFIEX_USB_EP_DATA`, sleep-confirm command IDs), shared driver state from `main.h`, and helper subsystems like WMM and 11h init (`mwifiex_wmm_init()`, `mwifiex_init_11h_params()`).
- Integration role: prepares the runtime state before command processing starts. It allocates command buffers and the prebuilt sleep-confirm skb, initializes queue/list heads and locks for every interface, and runs per-interface init commands after firmware becomes active.
- Risks: `mwifiex_init_fw()` returns early on failures after partial allocation/init; cleanup is expected from higher layers, so callers must unwind correctly. `wakeup_timer_fn()` forcefully sets `hw_status = RESET` and cancels pending commands before optional `card_reset()`, so race handling around wake failures is critical.
- Study notes: `mwifiex_dnld_fw()` has “winner” arbitration for shared-download environments and separate “firmware already running” and “firmware active after download” checks. `mwifiex_invalidate_lists()` invalidates list heads with `list_del()`, so it is a teardown helper, not a reusable reset primitive.
