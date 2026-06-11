# Research: sources/bpf-next/drivers/net/ieee802154/fakelb.c

Source group: `group-002683-4b61182fb545`
Grouped report: `Docs/researches/groups/group-002683-4b61182fb545_research.md`

## `sources/bpf-next/drivers/net/ieee802154/fakelb.c`
- Purpose: Minimal software loopback pseudo-radio for IEEE 802.15.4, forwarding transmitted frames to other active fake PHYs on the same page/channel.
- Important symbols/config: `struct fakelb_phy` stores channel/page/suspend state; global `fakelb_phys` and `fakelb_ifup_phys` lists model registered and active radios; `fakelb_ops` implements a tiny async TX/start/stop/channel API.
- Dependencies/integration: Platform-driver based, allocates `ieee802154_hw` instances, advertises many channel pages, and uses `ieee802154_rx_irqsafe()` / `ieee802154_xmit_complete()` to behave like a driver without real hardware.
- Risks/study notes: No realistic filtering, timing, RSSI/LQI, ACK, or hardware error model; global lists plus manual locking are simple but not feature-rich; marked deprecated in favor of `mac802154_hwsim`, so it is mostly useful as a historical/reference implementation.
