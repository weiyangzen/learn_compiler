# Research: sources/bpf-next/drivers/usb/gadget/epautoconf.c

Source group: `group-003414-944ec911fc6f`
Grouped report: `Docs/researches/groups/group-003414-944ec911fc6f_research.md`

## `sources/bpf-next/drivers/usb/gadget/epautoconf.c`
- Purpose: endpoint autoconfiguration helper for gadget functions. It chooses suitable UDC endpoints for requested descriptors and maintains “claimed” state across function binding.
- Important symbols: `usb_ep_autoconfig_ss()` matches an endpoint against endpoint + SS companion descriptors, using `gadget->ops->match_ep` first and then generic matching; `usb_ep_autoconfig()` wraps it for non-SS callers and clamps FS bulk maxpacket to 64; `usb_ep_autoconfig_release()` unclaims an endpoint; `usb_ep_autoconfig_reset()` clears all claims and assigned endpoint numbers.
- Dependencies/configuration: depends on `usb_gadget_ep_match_desc()` and UDC endpoint naming/numbering conventions. Address assignment parses `ep->name[2...]` when possible, otherwise auto-increments `gadget->in_epnum`/`out_epnum`.
- Integration role: function drivers such as ACM/ECM/EEM call this during `bind()` to reserve endpoints before copying descriptors. `composite.c` resets autoconfig state after config binding or cleanup.
- Risks: endpoint numbering fallback depends on endpoint names or limited 1..15 counters; unusual UDC naming could reduce determinism. Claimed state is mutable global gadget state, so missed `reset()`/release paths can starve later functions.
- Study notes: autoconfig only picks endpoints and patches `bEndpointAddress`; actual speed-specific descriptors are still selected later by `config_ep_by_speed()`.
