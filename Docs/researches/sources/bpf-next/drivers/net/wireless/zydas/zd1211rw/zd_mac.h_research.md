# Research: sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_mac.h

Source group: `group-002920-d1d2cc71e9db`
Grouped report: `Docs/researches/groups/group-002920-d1d2cc71e9db_research.md`

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_mac.h`
- Purpose: MAC/RX/TX wire-format definitions plus the main `struct zd_mac` state container shared across MAC, chip, and USB layers.
- Important symbols: packed `struct zd_ctrlset`, `struct rx_status`, `struct tx_status`, rate/modulation macros (`ZD_CCK_RATE_*`, `ZD_OFDM_RATE_*`), `struct tx_retry_rate`, `struct beacon`, `struct housekeeping`, and `struct zd_mac`.
- Dependencies/integration: includes `zd_chip.h`; the packed structs are device/firmware ABI and are directly pushed onto TX skbs or read from RX/interrupt buffers.
- Risks: control-set/rx-status layout must stay exact; `ack_wait_queue`/`ack_pending` implement internal TX completion bookkeeping and are easy to desynchronize if caller assumptions change; fixed channel/rate array sizes assume 2.4 GHz only.
- Study notes: helper macros distinguish “pure” rate from modulation type; `zd_mac_get_perm_addr()` reaches into `wiphy->perm_addr`, which is populated during preinit.
