# Research: sources/bpf-next/drivers/platform/x86/xo1-rfkill.c

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/platform/x86/xo1-rfkill.c`
Purpose: platform rfkill driver for OLPC XO-1 WLAN reset control via the embedded controller. Important symbols: global `card_blocked`, `rfkill_set_block`, `rfkill_ops`, and the platform-driver probe/remove pair. Dependencies: rfkill core and OLPC EC command interface (`olpc_ec_cmd`, `EC_WLAN_ENTER_RESET`, `EC_WLAN_LEAVE_RESET`). Integration role: exposes a `RFKILL_TYPE_WLAN` switch; state changes translate directly into EC commands and update the cached block state on success. Risks: cached `card_blocked` is file-global, so multiple instances would share state, though platform naming suggests only one instance exists; no explicit initial hardware-state sync is done at probe. Study notes: this is an older, direct-style rfkill driver with explicit `rfkill_alloc/register/destroy` lifecycle.
