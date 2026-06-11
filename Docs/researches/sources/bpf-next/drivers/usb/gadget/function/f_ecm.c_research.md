# Research: sources/bpf-next/drivers/usb/gadget/function/f_ecm.c

Source group: `group-003414-944ec911fc6f`
Grouped report: `Docs/researches/groups/group-003414-944ec911fc6f_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_ecm.c`
- Purpose: CDC ECM Ethernet function driver built on `gether`. It exposes a control interface plus a data interface with altsettings and CDC Ethernet notifications.
- Important symbols: `struct f_ecm` holds `gether`, control/data interface IDs, MAC string buffer, notify endpoint/request, notification FSM (`ECM_NOTIFY_*`), and open state. Descriptor sets define IAD, CDC Ethernet descriptors, a status interrupt endpoint, and data interface altsettings 0/1. `ecm_setup()` handles `USB_CDC_SET_ETHERNET_PACKET_FILTER`. `ecm_set_alt()` enables control interface notify endpoint or data altsetting 1 traffic path. `ecm_notify()`/`ecm_do_notify()` emit network-connection and speed-change notifications. `ecm_get_alt()` and `ecm_get_status()` support composite USB 3 interface state queries.
- Dependencies/configuration: depends on `u_ether.h`, `u_ether_configfs.h`, `u_ecm.h`, `gether_*` helpers, and `can_support_ecm()`. Configfs-facing attributes come from macros like `USB_ETHERNET_CONFIGFS_ITEM_ATTR_*`.
- Integration role: uses the composite framework’s multi-interface and altsetting support more heavily than ACM/EEM. It registers or attaches a backing netdev at bind time via `f_ecm_opts`, binds endpoints/descriptors, and then lets `gether` handle packet I/O when the host selects altsetting 1.
- Risks: altsetting transitions and notification sequencing are stateful; `ecm_notify_state` plus `notify_count` must stay consistent across disconnect/shutdown paths. Bind/unbind shares a netdev across references using `bind_count`, `refcnt`, and `bound`; misuse would leak attachment state. Like ACM, static descriptors are patched before copying, so ordering matters.
- Study notes: this file is a good example of a function that truly requires `get_alt()` because its data interface has a nop altsetting and an active altsetting.
