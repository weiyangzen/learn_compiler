# Research: sources/bpf-next/drivers/net/ipa/ipa_modem.c

Source group: `group-002685-3c7c12c5eebb`
Grouped report: `Docs/researches/groups/group-002685-3c7c12c5eebb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_modem.c`
- Exposes the modem-facing IPA datapath as a Linux `net_device`, handles TX/RX data-path glue, and integrates modem SSR events with IPA recovery.
- Important symbols: `ipa_open()`/`ipa_stop()` enable and disable AP modem TX/RX endpoints under runtime PM; `ipa_start_xmit()` enforces QMAP protocol, coordinates netdev queue stop/wake around runtime PM, and hands skbs to `ipa_endpoint_skb_tx()`; `ipa_modem_start()`/`ipa_modem_stop()` create and destroy the `rmnet_ipa%d` device and bind endpoint `netdev` pointers.
- Risks/study notes: queue/power interaction is intentionally conservative to avoid ordering races; `ipa_modem_crashed()` is the recovery sequence after SSR or clean stop, pausing modem endpoints, clearing HOLB, resetting tables/exception routing, stopping the netdev, and zeroing modem-owned memory.
