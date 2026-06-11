# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_ptp.c

Source group: `group-002392-d5ff1b573a81`
Grouped report: `Docs/researches/groups/group-002392-d5ff1b573a81_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_ptp.c`
- Purpose: full PTP/1588 support layer: clock registration, timestamp conversion, dedicated PTP rings/IRQ/NAPI, hwtstamp filters, GPIO perout/PPS/extts, timeout handling, and link-speed-dependent ingress/egress correction.
- Important symbols/config: private `struct aq_ptp_s`; `aq_ptp_tm_offset_set`; skb ring helpers for pending TX timestamp SKBs; `aq_ptp_adjfine/adjtime/gettime/settime`; filter setup in `aq_ptp_prepare_filters`; ring/NAPI path `aq_ptp_poll`; clock bring-up in `aq_ptp_init`; external timestamp polling via `poll_sync`.
- Dependencies/integration: gated by `CONFIG_PTP_1588_CLOCK`; depends on hardware ops for timestamp reads/conversion/GPIO control, on NIC filter reservation APIs, on ring primitives for dedicated PTP TX/RX/HWTS rings, and on PCI IRQ allocation.
- Risks/study notes: this layer is tightly coupled to hardware capabilities and firmware mailbox data; timestamp delivery relies on skb FIFO ordering in `skb_ring`; TX timeout cleanup can drop outstanding timestamp associations; filter enable/disable paths manipulate shared NIC filter resources; extts support polls a PHY-backed timestamp source instead of receiving edge interrupts directly.
