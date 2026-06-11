# Research: sources/bpf-next/drivers/net/usb/ipheth.c

Source group: `group-002708-3770ce1aa27a`
Grouped report: `Docs/researches/groups/group-002708-3770ce1aa27a_research.md`

## `sources/bpf-next/drivers/net/usb/ipheth.c`
- Purpose: Apple iPhone USB Ethernet driver for tethering, supporting both legacy raw-RX framing and a limited Apple-specific NCM-like RX mode.
- Important symbols/configuration: `struct ipheth_device` holds URBs, coherent buffers, carrier poll work, endpoint numbers, and an RX callback selector. `IPHETH_CMD_GET_MACADDR`, `IPHETH_CMD_ENABLE_NCM`, and `IPHETH_CMD_CARRIER_CHECK` are the key control requests. `IPHETH_INTFNUM`/`IPHETH_ALT_INTFNUM` drive alternate-setting selection on open.
- Data path details: TX is plain bulk send of Ethernet frames with no NCM encapsulation. RX dispatches through `dev->rcvbulk_callback`: legacy mode strips `IPHETH_IP_ALIGN`, while NCM mode parses `usb_cdc_ncm_nth16` plus a fixed-size `ndp16` table and emits one skb per DPE entry. The comment explicitly documents that only RX uses this NCM subset.
- Dependencies/integration: uses netdev directly rather than usbnet, plus USB CDC NCM header structs for parsing. Carrier state is polled with delayed work instead of link interrupts. Probe discovers endpoints from alternate setting 1 with `usb_find_common_endpoints_reverse()`, allocates coherent DMA buffers, optionally enables NCM, then registers an Ethernet netdev.
- Risks: `ipheth_close()` stops queue and cancels carrier work but does not kill URBs; teardown relies on disconnect rather than ndo_stop, so behavior across repeated open/close cycles depends on USB/core semantics. NCM parsing assumes a fixed `NDP16` layout and rejects anything outside that narrow Apple-specific subset. `confirmed_pairing` gates carrier checks; before any successful RX callback, pairing failures can look like a silent link-down.
- Study notes: the most interesting part is the constrained NCM RX parser, which deliberately avoids becoming a full CDC NCM implementation. Compare `ipheth_enable_ncm()` and `ipheth_rcvbulk_callback_ncm()` to understand how Apple’s tethering deviates from descriptor-compliant NCM devices.
