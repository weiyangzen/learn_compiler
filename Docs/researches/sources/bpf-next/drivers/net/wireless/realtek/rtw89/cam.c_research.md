# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/cam.c

Source group: `group-002889-6ab52ce2dbde`
Grouped report: `Docs/researches/groups/group-002889-6ab52ce2dbde_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/cam.c`
- Purpose: implements CAM management for security keys, address CAM, and BSSID CAM, plus the H2C payload filling needed to push those tables into firmware/hardware.
- Important symbols/configuration: key installation flows through `rtw89_cam_sec_key_add()` → `rtw89_cam_sec_key_install()` → `rtw89_cam_send_sec_key_cmd()` and then address-table attachment. `rtw89_cam_get_avail_sec_cam()` allocates CAM slots, including paired slots for 256-bit keys. `rtw89_cam_fill_addr_cam_info()` and `rtw89_cam_fill_bssid_cam_info()` serialize software state into H2C register words. `rtw89_cam_fill_dctl_sec_cam_info_v1/v2/v3()` support multiple firmware descriptor layouts, including MLD-specific address fields in v2/v3.
- Dependencies: depends on `cam.h` bitfield definitions and on firmware/MAC helpers from `fw.h`, `mac.h`, `ps.h`, and logging from `debug.h`. It also depends heavily on mac80211 types (`ieee80211_vif`, `ieee80211_sta`, `ieee80211_key_conf`) and driver-private link abstractions from `core.h`.
- Integration role: this file is the bridge between mac80211 key lifecycle events and Realtek firmware CAM state. It manages global CAM bitmaps in `rtwdev->cam_info`, per-link/per-station address CAM bindings, MLO-specific link handling, and WoWLAN transmit-IV propagation in DCTL updates.
- Risks: the MLD pairwise attach path in `rtw89_cam_attach_sec_cam()` iterates links without rollback if a later `__rtw89_cam_attach_sec_cam()` fails, so earlier links may remain attached while global cleanup only frees the `sec_cam` object and bitmap slot. `rtw89_cam_sec_key_del()` frees local state even if detach/update returns an error, which can leave software and firmware CAM state diverged. Error handling around multi-step FW updates is otherwise best-effort logging rather than transactional.
- Study notes: WEP forces `sec_ent_mode = RTW89_ADDR_CAM_SEC_ALL_UNI`; BIP keys are assigned from dedicated address-CAM slots; 256-bit CCMP/GCMP use the “ext key” second CAM entry. The address hash and field packing paths are worth tracing alongside the corresponding firmware command definitions if you need exact on-wire semantics.
