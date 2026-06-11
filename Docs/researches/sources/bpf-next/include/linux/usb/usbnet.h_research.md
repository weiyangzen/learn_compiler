# Research: sources/bpf-next/include/linux/usb/usbnet.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/usb/usbnet.h`
Purpose: core interface for USB networking minidrivers. Important symbols: `struct usbnet`, `struct driver_info`, CDC helper `struct cdc_state`, event/flag definitions, command helpers, RX/TX queue helpers, MII/ethtool APIs. Dependencies: USB core, netdevice, skb, MII, spinlocks/workqueues/timers. Integration role: common substrate for many USB Ethernet/WWAN/WLAN-like drivers that only supply framing/chip-specific callbacks. Risks: `driver_info` flags heavily alter core behavior; multiple async paths (`bh_work`, `kevent`, interrupt URB) mean minidrivers must honor locking and lifecycle; `usbnet_set_skb_tx_stats()` is mandatory for `FLAG_MULTI_PACKET`. Study notes: `usbnet` owns both transport state and netdev-facing state; `EVENT_UNPLUG` is specially documented because teardown ordering is delicate.
