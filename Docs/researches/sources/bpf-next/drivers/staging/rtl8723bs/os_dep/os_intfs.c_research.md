# Research: sources/bpf-next/drivers/staging/rtl8723bs/os_dep/os_intfs.c

Source group: `group-003350-9a9c555e0cfb`
Grouped report: `Docs/researches/groups/group-003350-9a9c555e0cfb_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/os_dep/os_intfs.c`
- Purpose: OS-facing driver core for network-device lifecycle, module parameters, driver-thread startup/shutdown, suspend/resume orchestration, and adapter default initialization.
- Important symbols/configuration: dozens of module params (`rtw_power_mgnt`, `rtw_ht_enable`, `rtw_bw_mode`, `rtw_ant_num`, etc.), `loadparam()`, `rtw_netdev_ops`, `rtw_init_netdev()`, `rtw_start_drv_threads()`, `rtw_init_default_value()`, `rtw_init_drv_sw()/rtw_free_drv_sw()`, `netdev_open()/netdev_close()`, suspend/resume helpers.
- Dependencies/integration: fills `registry_priv`, wires `ndo_start_xmit = rtw_xmit_entry`, calls cfg80211 init (`rtw_cfg80211_init_wiphy`), HAL init/deinit, MLME/XMIT/RECV/STA/PWR subsystems, and PM/BT coexistence hooks. `sdio_intf.c` builds on these lifecycle functions.
- Integration role: converts static module configuration into runtime registry state, then binds the adapter to Linux netdev semantics and PM semantics.
- Risks: many global module params become implicit ABI/config surface. Error unwinding is complex and crosses HAL, threads, netdev, cfg80211, and PM state. Some suspend/resume paths assume ordering between scan/link/threads and hardware power transitions.
- Study notes: understand `loadparam()` and `_netdev_open()` first; they define most runtime defaults and boot sequence assumptions.
