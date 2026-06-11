# Research: sources/bpf-next/net/wireless/sysfs.c

Source group: `group-004156-e15b43faea1e`
Grouped report: `Docs/researches/groups/group-004156-e15b43faea1e_research.md`

## `sources/bpf-next/net/wireless/sysfs.c`
- Purpose: registers `/sys/class/ieee80211/<wiphy>/` and implements default readable attributes plus suspend/resume hooks for `wiphy` devices.
- Important symbols/config: `SHOW_FMT`-generated attributes (`index`, `macaddress`, `address_mask`), custom `name_show()`/`addresses_show()`, `ieee80211_class`, and PM callbacks `wiphy_suspend()`/`wiphy_resume()`.
- Dependencies/integration: bridges device core/class registration with cfg80211 internals; suspend path coordinates with RTNL, wiphy lock, wowlan config, `cfg80211_leave_all()`, `cfg80211_process_*()`, and driver `rdev_suspend()/resume()`.
- Risks/study notes: suspend behavior bifurcates on WoWLAN support and may force disconnect/leave paths before calling driver suspend. Resume explicitly ages cached scan results via `cfg80211_bss_age()`, so scan freshness depends on PM timing.
