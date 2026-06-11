# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/tx.h

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/tx.h`
- Purpose: wl1251 TX-path constants and firmware-visible TX descriptor/result layouts.
- Important symbols/config: `struct tx_control`, `struct tx_double_buffer_desc`, and `struct tx_result` are packed transport/firmware ABIs; `wl1251_tx_get_queue()` maps mac80211 queue IDs to firmware QoS ACs.
- Dependencies/integration: included by `tx.c` and indirectly by allocation/headroom code in `main.c`.
- Risks/study notes: descriptor fields are tightly packed bitfields and endian-sensitive; any compiler/layout assumptions are kernel-ABI critical. Comments document a 16-entry cyclic completion ring, matching `wl->tx_frames[16]`.
