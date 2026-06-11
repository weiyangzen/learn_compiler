# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/core.c

Source group: `group-002862-56ad2945956c`
Grouped report: `Docs/researches/groups/group-002862-56ad2945956c_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/core.c`
- Purpose: central mac80211-facing glue for rtlwifi. It defines `rtl_ops`, firmware load callbacks, interface lifecycle, tx path entry, channel/config updates, key setup, WoWLAN suspend/resume, TSF helpers, AMPDU hooks, scan notifications, and assorted shared helpers exported to chipset-specific code.
- Important symbols/configuration: exported channel tables `channel5g` / `channel5g_80m`; delay helpers `rtl_addr_delay()` and `rtl_rfreg_delay()`; firmware path via `rtl_fw_do_work()` with optional `cfg->alt_fw_name`; mac80211 ops such as `rtl_op_start/stop/tx/config/set_key/bss_info_changed`; power-sequence interpreter `rtl_hal_pwrseqcmdparsing()`; descriptor-path helper `rtl_cmd_send_packet()`; DIG init `rtl_dm_diginit()`.
- Dependencies: heavy use of `struct rtl_priv` submodules from `wifi.h` (`rtlhal`, `mac80211`, `psc`, locks, cfg ops, intf ops), Linux firmware API, cfg80211/mac80211, CAM/security helpers, power-save helpers, and BT coexist callbacks.
- Integration role: this is the shared core every bus/chip backend plugs into. Chip-specific `cfg->ops` and bus-specific `intf_ops` provide the hardware actions, while this file handles policy and mac80211 state translation.
- Risks: dense shared-state mutation under mixed mutex/spinlock/workqueue/tasklet contexts; many hardware behaviors depend on magic constants and per-chip `cfg->ops`; key handling mixes HW/SW crypto fallback and can diverge by mode; WoWLAN pattern translation is easy to break because it rewrites OS Ethernet masks into HW 802.11 matching format.
- Study notes: trace `rtl_ops` first, then follow `cfg->ops` and `intf_ops` indirections; `rtl_op_bss_info_changed()` is the main link-state convergence point; channel width handling in `rtl_op_config()` is where 20/40/80 MHz state becomes hardware settings.
