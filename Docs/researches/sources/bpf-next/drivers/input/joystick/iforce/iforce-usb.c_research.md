# Research: sources/bpf-next/drivers/input/joystick/iforce/iforce-usb.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/iforce/iforce-usb.c`
- Purpose: USB transport for I-Force devices using interrupt URBs for input and output plus vendor control transfers for ID queries.
- Important symbols/config: `struct iforce_usb`; `__iforce_usb_xmit()` drains one queued packet into the OUT interrupt URB; `iforce_usb_irq()` handles inbound reports; `iforce_usb_get_id()` uses `usb_control_msg()` keyed by the query ID.
- Dependencies/integration: requires two interrupt endpoints; supplies USB `iforce_xport_ops`; probe allocates URBs, fills them, then delegates to `iforce_init_device()`.
- Risks/study notes: endpoint order is assumed (`endpoint[0]` IN, `endpoint[1]` OUT) rather than searched by address/type; transport keeps `IFORCE_XMIT_RUNNING` set until OUT URB completion, so completion ordering matters; teardown relies on `input_unregister_device()` before freeing URBs.
