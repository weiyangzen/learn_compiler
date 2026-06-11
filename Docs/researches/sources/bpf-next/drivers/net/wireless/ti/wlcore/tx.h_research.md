# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/tx.h

Source group: `group-002918-f0ccc77e2b64`
Grouped report: `Docs/researches/groups/group-002918-f0ccc77e2b64_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/tx.h`
- Purpose: TX-path ABI/control header. It defines firmware descriptor/result layouts, TX attribute bitfields, queue-stop reasons, alignment constants, and public TX helper prototypes.
- Important symbols/configuration:
  - Lifetime constants: `TX_HW_MGMT_PKT_LIFETIME_TU`, `TX_HW_AP_MODE_PKT_LIFETIME_TU`.
  - TX attribute mask/offset definitions: `TX_HW_ATTR_*`, `TX_HW_ATTR_OFST_*`.
  - Descriptor/result ring sizes: `TX_HW_RESULT_QUEUE_LEN`, `TX_HW_RESULT_QUEUE_LEN_MASK`.
  - Per-chip TX memory metadata structs: `wl127x_tx_mem`, `wl128x_tx_mem`, `wl18xx_tx_mem`.
  - Firmware-facing packed structs: `wl1271_tx_hw_descr`, `wl1271_tx_hw_res_descr`, `wl1271_tx_hw_res_if`.
  - Queue mapping helpers: `wl1271_tx_get_queue()`, `wlcore_tx_get_mac80211_queue()`, `wl1271_tx_total_queue_count()`.
  - Flow-control enum: `enum wlcore_queue_stop_reason`.
- Dependencies:
  - Depends on queue/AC constants such as `CONF_TX_AC_*`, `CONF_TX_MAX_AC_COUNT`, `NUM_TX_QUEUES`, and core types like `struct wl1271`, `struct wl12xx_vif`.
  - Used directly by `tx.c` and any lower-layer hardware-specific code that fills descriptor fields.
- Integration role:
  - Serves as the contract between generic wlcore TX logic and firmware/bus-specific implementations.
  - `WL12XX_BUS_BLOCK_SIZE` ties descriptor encoding to bus-block padding constraints, especially on wl128x SDIO aggregation.
- Risks:
  - `__packed` firmware structs are binary-interface critical; field order/size changes would break device communication.
  - Queue mapping helpers default unknown values to BE, which is safe-ish but can hide caller bugs.
  - `WL12XX_BUS_BLOCK_SIZE` depends on `extra_bytes` being `u8`; a type change would silently change padding behavior.
- Study notes:
  - Treat `wl1271_tx_hw_descr` and `wl1271_tx_hw_res_descr` as the key wire-format structures for TX submit/completion.
  - The header reveals cross-family divergence: common logic exists, but descriptor memory accounting differs per chip family.
