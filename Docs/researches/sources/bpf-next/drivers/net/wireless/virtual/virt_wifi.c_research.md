# Research: sources/bpf-next/drivers/net/wireless/virtual/virt_wifi.c

Source group: `group-002919-642886530bad`
Grouped report: `Docs/researches/groups/group-002919-642886530bad_research.md`

## `sources/bpf-next/drivers/net/wireless/virtual/virt_wifi.c`
- Purpose: lightweight fake `cfg80211` implementation that wraps a normal Ethernet lower device and makes it appear as a station-mode Wi-Fi interface.
- Important state: `common_wiphy` is global and shared by all `virt_wifi` links. `struct virt_wifi_wiphy_priv` holds scan state, and `struct virt_wifi_netdev_priv` holds per-interface connect state, requested SSID/BSSID, carrier state, and simple TX counters.
- Exposed wireless model: one 2.4 GHz channel and one 5 GHz channel are advertised, with fixed HT/VHT capabilities and a synthetic AP identified by `fake_router_bssid` and SSID `VirtWifi`. Scans always report that one AP through `virt_wifi_inform_bss()`.
- Driver flow: `virt_wifi_make_wiphy()` registers a station-only `wiphy`; `virt_wifi_newlink()` stacks a new upper device over a lower Ethernet device, installs an RX handler, allocates `ieee80211_ptr`, and registers the upper netdev. RX packets are redirected to the upper device only when “connected”.
- Async behavior: scan and connect are both simulated with `delayed_work`, using two-second completion latency. Completion paths call cfg80211 helpers (`cfg80211_scan_done`, `cfg80211_connect_result`, `cfg80211_disconnected`) rather than manipulating nl80211 directly.
- Integration role: this is an `rtnl_link_ops` provider with kind `virt_wifi`, plus a netdevice notifier that tears down virtual Wi-Fi devices if the lower device disappears.
- Risks visible here:
  - `virt_wifi_connect_complete()` unconditionally calls `netif_carrier_on()` even when connection failed, which can make link state misleading.
  - The AP model is intentionally unrealistic: fixed SSID/BSSID/channel set, no auth/RSN handling, and only station mode.
  - `virt_wifi_scan()` ignores requested channels/SSIDs and always reports the same 5 GHz BSS.
- Study notes: the cleanest reading order is `virt_wifi_newlink()` -> `virt_wifi_connect()`/`virt_wifi_connect_complete()` -> `virt_wifi_rx_handler()`. That shows how the file maps Ethernet traffic into a minimal cfg80211 station abstraction.
