# Research: sources/bpf-next/drivers/net/usb/kalmia.c

Source group: `group-002708-3770ce1aa27a`
Grouped report: `Docs/researches/groups/group-002708-3770ce1aa27a_research.md`

## `sources/bpf-next/drivers/net/usb/kalmia.c`
- Purpose: usbnet driver for Samsung Kalmia LTE modems, handling a proprietary initialization handshake plus proprietary packet framing on the data interface.
- Important symbols/configuration: `kalmia_init_and_get_ethernet_addr()` sends two fixed init packets, receives responses, and extracts the modem MAC from the second response. `KALMIA_HEADER_LENGTH` and `KALMIA_ALIGN_SIZE` define the wire framing. `kalmia_bind()` only accepts vendor-specific interfaces and hardcodes bulk endpoints `0x81`/`0x02`.
- Data path details: `kalmia_tx_fixup()` prepends a 6-byte `0x57 0x44` header, writes payload length and Ethernet type bytes, and pads to 4-byte alignment. `kalmia_rx_fixup()` walks one or more framed packets inside a USB buffer, recognizes expected but undocumented non-data headers, detects an end-of-USB-packet marker (`0x57 0x5a ...`), clones intermediate skbs for multi-frame URBs, and returns the last skb to usbnet.
- Dependencies/integration: built atop usbnet, with local bind/TX/RX fixup logic only. Runtime usage assumes a separate ACM/option-style control path in userspace/kernel for AT commands while this driver only exposes the data netdev.
- Risks: endpoint numbers are hardcoded after a bulk-endpoint presence check, so interface variants with different addresses would fail. RX parsing tolerates undocumented frames but still relies on empirically discovered markers and lengths; malformed framing could desynchronize packet extraction. Initialization uses synchronous bulk messaging in probe/bind path, which can be brittle if devices respond differently.
- Study notes: the comments are unusually important here because much of the protocol is reverse-engineered. For ABI/protocol understanding, `kalmia_tx_fixup()` and `kalmia_rx_fixup()` are the core of the device contract.
