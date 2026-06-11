# Research: sources/bpf-next/drivers/net/usb/cdc_ncm.c

Source group: `group-002707-ff9f4d2ab892`
Grouped report: `Docs/researches/groups/group-002707-ff9f4d2ab892_research.md`

## `sources/bpf-next/drivers/net/usb/cdc_ncm.c`

Purpose: full CDC NCM usbnet driver and common library for NCM/MBIM framing, NTB parameter negotiation, coalesced TX assembly, RX NTB parsing, sysfs tuning, and statistics.

Important symbols/configuration: `prefer_mbim` module param affects dual NCM/MBIM function altsetting choice; `struct cdc_ncm_ctx` is the central runtime state (stored in `dev->data[0]`); sysfs attributes expose `min_tx_pkt`, `rx_max`, `tx_max`, `tx_timer_usecs`, `ndp_to_end`, and device NTB parameters; `cdc_ncm_bind_common()` claims interfaces, parses descriptors, initializes NCM state, toggles altsettings, negotiates NTB format/size, and installs custom ops; `cdc_ncm_fill_tx_frame()` is the main NTB builder with timer-driven coalescing and delayed NDP support; `cdc_ncm_rx_fixup()` parses NTH/NDP/DPE tables and returns individual skbs.

Dependencies: usbnet, CDC/NCM descriptors, hrtimer + tasklet for deferred TX flush, ethtool stats, sysfs, MBIM-aware helpers, exported symbols reused by `cdc_mbim`.

Integration role: both standalone driver (`cdc_ncm_driver`) and shared implementation layer; multiple `driver_info` variants encode quirks such as ZLP, Apple tethering/private interfaces, WWAN classification, and no-ARP behavior.

Risks: complex state machine around TX buffering, low-memory fallback, timer restarts, and delayed NDP placement; heavy reliance on descriptor values with sanitization but still plenty of edge cases; `dev->data[0]` type-punning is fragile; RX verification guards are critical because malformed NTBs can otherwise walk out-of-bounds.

Study notes: learn in three passes: `cdc_ncm_bind_common()` for setup, `cdc_ncm_fill_tx_frame()` for TX aggregation, `cdc_ncm_rx_verify_*` + `cdc_ncm_rx_fixup()` for RX parsing. The sysfs knobs are not cosmetic; they materially change transfer sizing and flush behavior.
