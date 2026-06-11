# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/cam.c

Source group: `group-002861-3472177a1c37`
Grouped report: `Docs/researches/groups/group-002861-3472177a1c37_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/cam.c`
- Purpose: hardware security CAM management for key programming, invalidation, reset, and software bookkeeping of used CAM slots.
- Important symbols/configuration: `rtl_cam_program_entry()` writes 8 CAM words per entry; `rtl_cam_add_one_entry()` computes `us_config` and programs a key; `rtl_cam_reset_all_entry()`, `rtl_cam_mark_invalid()`, `rtl_cam_empty_entry()`, `rtl_cam_get_free_entry()`, and `rtl_cam_del_entry()` handle lifecycle and slot tracking.
- Dependencies/integration: depends on `rtl_priv->cfg->maps[...]` register map indices (`WCAMI`, `RWCAM`, `SEC_CAM_*`) and on `rtlpriv->sec` software state (`hwsec_cam_bitmap`, per-entry MAC cache, encryption algorithm fields).
- Risks: no local locking around CAM bitmap/address bookkeeping, so callers must serialize; `rtl_cam_delete_one_entry()` ignores its `mac_addr` parameter and deletes strictly by key index; programming logic is tightly coupled to hardware word layout and endian packing.
- Study notes: the key write format is explicit here: CAM word 0 packs config plus MAC[0:1], word 1 packs MAC[2:5], later words pack the 128-bit key material.
