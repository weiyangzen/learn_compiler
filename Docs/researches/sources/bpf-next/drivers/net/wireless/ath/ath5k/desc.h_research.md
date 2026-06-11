# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/desc.h

Source group: `group-002746-d6bdfd0402b2`
Grouped report: `Docs/researches/groups/group-002746-d6bdfd0402b2_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/desc.h`
- Purpose: packed descriptor ABI for ath5k DMA rings.
- Important symbols: packed/aligned structs for RX control/status, 2-word TX control, 4-word TX control, common TX status, versioned TX descriptors, common RX descriptors, and top-level `struct ath5k_desc`. It also defines all descriptor field masks/shifts, RX PHY error codes, and software descriptor flags (`AR5K_RXDESC_INTREQ`, `AR5K_TXDESC_*`).
- Dependencies: this header is consumed by `ath5k.h`, `base.c`, `debug.c`, and `desc.c`. The bit masks are hardware-facing and effectively part of the device ABI.
- Integration role: the entire DMA engine depends on these exact layouts. Software fills `ds_link`, `ds_data`, and versioned control words; hardware writes back status words that `desc.c` later interprets.
- Risks: several macros are not pure constants and reference `ah` in the macro body (`AR5K_2W_TX_DESC_CTL0_ANT_MODE_XMIT`, `AR5K_2W_TX_DESC_CTL1_ENC_KEY_IDX`), so misuse outside the expected context can silently fail; ABI breakage here would be catastrophic because structs are marked `__packed __aligned(4)` for MMIO/DMA compatibility.
- Study notes: if you want to understand what the hardware sees, this is the authoritative file. Read the masks first, then the composite descriptor structs, then the parsing logic in `desc.c`.
