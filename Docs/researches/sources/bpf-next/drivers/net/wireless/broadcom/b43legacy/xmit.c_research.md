# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/xmit.c

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/xmit.c`
- Purpose: shared TX/RX framing logic for b43legacy, independent of whether the transport is DMA or PIO.
- Important symbols: PLCP helpers (`b43legacy_generate_plcp_hdr()`, ratecode mappers), `generate_txhdr_fw3()` for firmware v3 TX descriptors, `b43legacy_rx()` for RX metadata/decryption handling, and TX-status normalization (`b43legacy_handle_txstatus()`, `...handle_hwtxstatus()`).
- Dependencies/integration: fed by PIO/DMA paths; depends on mac80211 rate control/RTS helpers, device key table state, TSF reader, and radio-specific RSSI postprocessing.
- Risks: TX path mutates `info->control.rates[0].count` for retry accounting, so callers must understand the side effect; RX path does manual IV/ICV stripping based on decrypted frame metadata; malformed lengths lead to silent drops.
- Study notes: treat this as the “firmware wire format” layer for legacy chips: PLCP generation, TX descriptor packing, and RX descriptor unpacking live here.
