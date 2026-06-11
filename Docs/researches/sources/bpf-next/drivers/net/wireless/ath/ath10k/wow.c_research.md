# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/wow.c

Source group: `group-002728-4d038dc4c265`
Grouped report: `Docs/researches/groups/group-002728-4d038dc4c265_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/wow.c`
- Purpose: ath10k WoWLAN suspend/resume implementation. It programs firmware wake events/patterns, handles scheduled net-detect (PNO/NLO), coordinates bus suspend/resume, and exposes mac80211 WOW callbacks.
- Important symbols:
  - `ath10k_wowlan_support`: exported capability template. Supports disconnect and magic-packet wake, plus packet pattern bounds from `wmi.h`.
  - Cleanup/setup paths:
    - `ath10k_wow_vif_cleanup()`, `ath10k_wow_cleanup()`: disable all wake events and delete all firmware patterns for each vdev.
    - `ath10k_vif_wow_set_wakeups()`, `ath10k_wow_set_wakeups()`: enable event bits per vdev type and install user-supplied patterns.
  - Packet translation:
    - `ath10k_wow_convert_8023_to_80211()`: rewrites cfg80211 Ethernet-pattern matching into native 802.11 + RFC1042 layout when firmware RX decap mode is native Wi-Fi.
  - PNO/NLO handling:
    - `ath10k_wmi_pno_check()`: validates and fills `struct wmi_pno_scan_req` from `cfg80211_sched_scan_request`.
    - `ath10k_vif_wow_clean_nlo()`, `ath10k_wow_nlo_cleanup()`: disable net-detect on resume.
  - Power sequencing:
    - `ath10k_wow_enable()`: sends WMI wow-enable and waits on `ar->target_suspend`.
    - `ath10k_wow_wakeup()`: sends host wake indication and waits on `ar->wow.wakeup_completed`.
    - `ath10k_wow_op_suspend()`, `ath10k_wow_op_resume()`, `ath10k_wow_op_set_wakeup()`, `ath10k_wow_init()`: mac80211/driver entry points.
- Dependencies/configuration:
  - Includes `mac.h`, `hif.h`, `core.h`, `debug.h`, `wmi.h`, `wmi-ops.h`, plus `<net/mac80211.h>`.
  - Assumes PM support and firmware feature bit `ATH10K_FW_FEATURE_WOWLAN_SUPPORT`.
  - Requires WMI services `WMI_SERVICE_WOW`, and optionally `WMI_SERVICE_NLO`.
  - Uses `ar->conf_mutex`, completion objects, vdev list traversal, and `ar->wmi.rx_decap_mode`.
- Integration role:
  - Bridges cfg80211/mac80211 WOW semantics to ath10k WMI firmware commands.
  - Couples firmware wake programming with HIF-level suspend/resume (`ath10k_hif_suspend()` / `ath10k_hif_resume()`).
  - Publishes final capability data into `ar->hw->wiphy->wowlan` during `ath10k_wow_init()`.
- Risks:
  - `ath10k_vif_wow_set_wakeups()` does not check the return value of `ath10k_wmi_wow_config_pno()` after `ath10k_wmi_pno_check()` succeeds, so PNO programming failure can be silent while the NLO wake bit is still enabled.
  - `ar->nlo_enabled` is device-global state while cleanup/programming is performed per-vif; that coupling may matter if multiple STA vdevs exist.
  - Pattern translation is offset- and length-sensitive; mistakes would cause firmware pattern mismatches rather than obvious crashes.
  - Suspend/resume error handling is asymmetric: suspend collapses failures to `1`, while resume may force device restart based on `ar->state`.
- Study notes:
  - The main execution path is `ath10k_wow_op_suspend()` -> cleanup -> set wakeups -> drain TX -> firmware wow enable -> HIF suspend, then inverse on resume.
  - Native-WiFi decap mode changes the user-visible pattern limits via `WOW_MAX_REDUCE`; that is the reason `ath10k_wow_init()` adjusts `pattern_max_len` and `max_pkt_offset`.
  - The event selection logic is vdev-type-specific: AP/IBSS primarily wake on management activity; STA adds disconnect, magic packet, and optional net-detect.
