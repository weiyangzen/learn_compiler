# Research: sources/bpf-next/drivers/net/usb/lg-vl600.c

Source group: `group-002709-dbbd9dcec761`
Grouped report: `Docs/researches/groups/group-002709-dbbd9dcec761_research.md`

## `sources/bpf-next/drivers/net/usb/lg-vl600.c`
- Purpose: `usbnet`-based driver for the LG VL600 LTE modem’s Ethernet function, translating between Linux Ethernet frames and the modem’s proprietary frame/packet encapsulation.
- Important symbols/config: `struct vl600_frame_hdr` and `struct vl600_pkt_hdr` define the private protocol; `struct vl600_state::current_rx_buf` holds cross-frame reassembly state; `vl600_rx_fixup()` reassembles batched/split frames and reconstructs Ethernet headers; `vl600_tx_fixup()` encapsulates outgoing Ethernet payloads and forces `ETH_P_IP` on transmit.
- Dependencies: built on `usbnet`/`usbnet_cdc_bind`, standard skbuff APIs, and Ethernet helpers. No private register protocol is exposed here; the core work is buffer surgery.
- Integration role: thin protocol shim on top of CDC-style transport. It suppresses ARP (`IFF_NOARP`), enables multicast for IPv6 NDP, and relies on `usbnet` for lifecycle, URBs, and status handling.
- Risks: RX parser trusts proprietary length/magic fields and can accumulate fragments in memory; special-case IPv6 detection by peeking at L3 version is heuristic; ARP handling is synthetic and reflects modem quirks, so behavior is tightly device-specific; static `serial` in `vl600_tx_fixup()` is global, not per-device.
- Study notes: packet header size is intentionally aligned with `struct ethhdr`, enabling in-place header replacement. The interesting logic is not link management but frame normalization around modem-specific multiplexing.
