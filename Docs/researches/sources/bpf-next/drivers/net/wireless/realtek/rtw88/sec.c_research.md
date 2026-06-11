# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/sec.c

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/sec.c`
- Purpose: hardware CAM/security-engine management.
- Important symbols: `rtw_sec_get_free_cam()`, `rtw_sec_write_cam()`, `rtw_sec_clear_cam()`, `rtw_sec_cam_pg_backup()`, and `rtw_sec_enable_sec_engine()`.
- Dependencies: shared security state `rtw_sec_desc`, CAM bookkeeping bitmaps, mac80211 key/station types, and raw register I/O.
- Integration role: installs per-station or group keys into hardware content-addressable memory and enables hardware encrypt/decrypt behavior.
- Risks: CAM layout is written word-by-word with fixed slot semantics; `default_key_search` changes free-slot selection by reserving entries 0..3 for default/group keys. `rtw_sec_clear_cam()` only zeros the first CAM word explicitly, so full hardware clear behavior depends on CAM semantics.
- Study notes: `rtw_sec_write_cam()` shows the hardware entry packing order and is the key function to inspect when debugging cipher/type mismatches.
