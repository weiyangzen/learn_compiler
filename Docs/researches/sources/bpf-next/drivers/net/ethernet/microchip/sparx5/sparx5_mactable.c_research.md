# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_mactable.c

Source group: `group-002593-03b98fcf0634`
Grouped report: `Docs/researches/groups/group-002593-03b98fcf0634_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_mactable.c`

Purpose: hardware MAC/FDB table management for the Sparx5 switch, plus a software shadow list used to reconcile hardware-learned entries with Linux bridge switchdev notifications. It handles direct learn/forget/lookup operations, multicast CPU sync hooks, periodic hardware table scans, and ageing configuration.

Important symbols/configuration:
- `MAC_CMD_*` defines the hardware MAC table command opcodes sent through `LRN_COMMON_ACCESS_CTRL`.
- `MAC_ENTRY_ADDR_TYPE_*` distinguishes unicast port destinations vs multicast index destinations in hardware entries.
- `struct sparx5_mact_entry` is the software shadow entry keyed by `(mac, vid, port)` with flags `MAC_ENT_ALIVE`, `MAC_ENT_MOVED`, `MAC_ENT_LOCK`.
- `sparx5_mact_wait_for_completion()` polls `LRN_COMMON_ACCESS_CTRL_MAC_TABLE_ACCESS_SHOT` with `readx_poll_timeout`; `TABLE_UPDATE_TIMEOUT_US` is 100 ms.
- `sparx5_mact_select()` packs `(vid, mac)` into `LRN_MAC_ACCESS_CFG_0/1`; `sparx5_mact_get()` unpacks them back.
- `sparx5_mact_learn()`, `sparx5_mact_find()`, `sparx5_mact_forget()`, `sparx5_mact_getnext()` are the core hardware accessors under `sparx5->lock`.
- `sparx5_add_mact_entry()` / `sparx5_del_mact_entry()` manage the SW list and emit `SWITCHDEV_FDB_ADD_TO_BRIDGE` / `SWITCHDEV_FDB_DEL_TO_BRIDGE`.
- `sparx5_mact_pull_work()` is the periodic reconciliation worker queued every `SPX5_MACT_PULL_DELAY`.
- `sparx5_set_ageing()` programs `LRN_AUTOAGE_CFG(0)` in 10 ms units.

Dependencies:
- Uses register helpers/macros from `sparx5_main.h` / `sparx5_main_regs.h`: `spx5_rd`, `spx5_wr`, `spx5_rmw`, `LRN_*`.
- Uses switchdev bridge notifier APIs from `<net/switchdev.h>`.
- Consumes `sparx5` state from the header: `lock`, `mact_lock`, `mact_entries`, `bridge_mask`, `ports`, `data->consts`, `mact_queue`.
- Multicast sync entry points integrate with netdev private data via `struct sparx5_port`.

Integration role:
- Bridges Linux FDB semantics to the hardware learning table.
- Keeps a software mirror so periodic pulls do not re-notify already-known entries and can detect disappeared/moved hardware-learned MACs.
- Initializes MAC table state during driver bring-up: flush all entries, set ageing, add broadcast-to-CPU entry, start workqueue scan loop.

Risks:
- `sparx5_del_mact_entry()` holds `mact_lock` while calling `sparx5_mact_forget()`, which takes `sparx5->lock`; any reverse lock order elsewhere would deadlock.
- `devm_kzalloc(..., GFP_ATOMIC)` is used outside obvious atomic context; conservative but may be unnecessarily restrictive.
- The worker scans until `sparx5_mact_get()` fails; error vs end-of-table is not distinguished here.
- `sparx5_add_mact_entry()` suppresses duplicate SW entries by checking hardware first, but races are still possible between hardware learning and worker reconciliation.
- Locked entries are skipped during `getnext()` when `SCAN_NEXT_IGNORE_LOCKED_ENA` is set; study whether this matches all intended callers.

Study notes:
- Follow the lifecycle: `mact_init()` -> bridge add/delete paths -> `mact_pull_work()` reconciliation -> `mact_deinit()`.
- The SW shadow table is not authoritative; hardware is treated as source of truth during periodic pull.
- Address encoding and `ADDR_TYPE` selection are central to understanding unicast vs multicast destination programming.
