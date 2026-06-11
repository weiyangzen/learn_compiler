# Research: sources/bpf-next/drivers/net/usb/cdc-phonet.c

Source group: `group-002707-ff9f4d2ab892`
Grouped report: `Docs/researches/groups/group-002707-ff9f4d2ab892_research.md`

## `sources/bpf-next/drivers/net/usb/cdc-phonet.c`

Purpose: USB CDC Phonet host driver exposing a Phonet network interface instead of Ethernet.

Important symbols/configuration: `struct usbpn_dev` tracks control/data interfaces, bulk pipes, RX URB ring, TX queue depth, and fragmented RX state in `rx_skb`; `usbpn_setup()` configures a point-to-point `ARPHRD_PHONET` netdev with 1-byte hardware address `PN_MEDIA_USB`; `usbpn_probe()` parses CDC headers and validates a union descriptor plus “Phonet magic”; `usbpn_open()` allocates `rxq_size` URBs and switches the data interface to the active altsetting.

Dependencies: CDC descriptor parsing, Phonet core (`phonet_header_ops`, `ETH_P_PHONET`, `if_phonet` ioctl types), USB bulk URBs, page-frag-backed skb assembly.

Integration role: claims both control and data interfaces, forces inactive altsetting until interface up, and maps USB bulk transfers directly onto Phonet packets.

Risks: RX completion builds multi-frag skb chains and drops if fragment count exceeds `MAX_SKB_FRAGS`; control/data interface ownership is sensitive during disconnect; TX queue accounting is manual; driver assumes exactly two altsettings and a specific endpoint count pattern.

Study notes: the main protocol distinction is that TX/RX payloads are native Phonet, not Ethernet; inspect `rx_complete()` carefully for fragment accumulation and end-of-message detection via short bulk transfer.
