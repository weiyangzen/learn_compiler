# Research: sources/bpf-next/drivers/net/usb/cdc_eem.c

Source group: `group-002707-ff9f4d2ab892`
Grouped report: `Docs/researches/groups/group-002707-ff9f4d2ab892_research.md`

## `sources/bpf-next/drivers/net/usb/cdc_eem.c`

Purpose: usbnet framing driver for CDC EEM devices, converting between USB EEM bundles/commands and Ethernet frames.

Important symbols/configuration: `EEM_HEAD` is the 2-byte framing header; `eem_tx_fixup()` appends CRC/FCS, prepends EEM headers, and adds a zero-length EEM packet when needed to avoid problematic USB padding; `eem_rx_fixup()` iterates through bundled EEM items, distinguishing data vs link commands via header bit 15; `eem_linkcmd()` sends EEM link-command replies, especially mandatory echo responses.

Dependencies: usbnet framework, CRC32 helpers, CDC EEM spec semantics, skb cloning/expansion.

Integration role: minimal `driver_info` binding on CDC EEM interface class/subclass/protocol; usbnet handles transport while this file provides framing logic only.

Risks: RX path intentionally consumes command-only bundles in ways usbnet may count as RX errors; correctness depends on CRC interpretation bit `BIT(14)` and command parsing; malformed length fields abort processing early.

Study notes: this file is small but protocol-dense; read the comment blocks in `eem_tx_fixup()` and `eem_rx_fixup()` as the effective ABI description.
