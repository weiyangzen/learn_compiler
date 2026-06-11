# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/key.c

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/key.c`
- Purpose: mac80211 key-install/remove implementation, translating Linux cipher/key material into firmware HIF key payloads and tracking firmware key slots.
- Important symbols: `wfx_alloc_key()/wfx_free_key()`, `fill_*` helpers for WEP/TKIP/CCMP/SMS4/AES-CMAC, `wfx_add_key()`, `wfx_remove_key()`, and `wfx_set_key()`. Depends on `hif_api_cmd.h` key structs and `hif_tx_mib.h`.
- Integration/risk/study notes: this is security-sensitive glue. Risks include exact byte ordering/sequence-counter layout, AP-vs-STA MIC-key choice for TKIP group keys, slot exhaustion via `key_map`, and limited error reporting (`-EOPNOTSUPP` used for multiple failure modes). Study with firmware key struct definitions.
