# Research: sources/bpf-next/drivers/usb/gadget/function/rndis.c

Source group: `group-003418-221a57338000`
Grouped report: `Docs/researches/groups/group-003418-221a57338000_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/rndis.c`
- Purpose: implements the RNDIS control-plane parser, OID query/set handling, response queueing, and packet header add/remove helpers for USB Ethernet gadgets.
- Important symbols/configuration: `oid_supported_list`, `rndis_msg_parser()`, `gen_ndis_query_resp()`, `gen_ndis_set_resp()`, registration APIs (`rndis_register()`, `rndis_deregister()`), response queue helpers, and debug procfs hooks under `CONFIG_USB_GADGET_DEBUG_FILES`.
- Dependencies: `u_rndis.h`, local `rndis.h`, `net_device` stats/carrier APIs, `ida` for instance numbering, optional procfs, and USB Ethernet glue (`gether`).
- Integration role: surrounding gadget Ethernet functions feed RNDIS control messages into `rndis_msg_parser()`, pull queued responses via `rndis_get_next_response()`, and use `rndis_signal_connect()`/`disconnect()` to mirror link state into the host-visible RNDIS state machine.
- Risks: parser takes only a raw buffer pointer and does not receive an explicit received-length argument, so most message-type handlers trust layout beyond minimal field reads; only a subset of OIDs is implemented; 64-bit net stats are truncated into 32-bit RNDIS replies.
- Study notes: the `RNDIS_OID_GEN_CURRENT_PACKET_FILTER` set path is the key state transition that starts/stops network queueing; `rndis_rm_hdr()` strips the packet wrapper by using the RNDIS `DataOffset` plus the mandated extra 8-byte bias.
