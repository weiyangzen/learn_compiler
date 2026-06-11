# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mcu.c

Source group: `group-002833-9c79c64bf2f9`
Grouped report: `Docs/researches/groups/group-002833-9c79c64bf2f9_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mcu.c`
Purpose: generic MCU message transport helpers for all `mt76` chips. It allocates framed SKBs with bus-specific head/tail room, serializes request/response exchange under `dev->mcu.mutex`, supports response waiting/retry, and streams firmware in chunks.

Important symbols/configuration: `__mt76_mcu_msg_alloc`, `mt76_mcu_get_response`, `mt76_mcu_rx_event`, `mt76_mcu_send_and_get_msg`, `mt76_mcu_skb_send_and_get_msg`, `__mt76_mcu_send_firmware`; behavior depends on `struct mt76_mcu_ops` hooks like `mcu_skb_prepare_msg`, `mcu_skb_send_msg`, `mcu_parse_response`, and `max_retry`. Integration role: chip-specific MCU implementations plug into this instead of duplicating queueing/retry/wait logic.

Risks/study notes: retries only happen when a prepared `orig_skb` exists and no MCU reset is in progress; response demux correctness relies entirely on chip-specific `mcu_parse_response`. SDIO has an early `bus_hung`/`MT76_RESET` bailout, so transport semantics differ slightly by bus.
