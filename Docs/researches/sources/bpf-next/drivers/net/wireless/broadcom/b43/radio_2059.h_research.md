# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2059.h

Source group: `group-002778-8da6ed1f6986`
Grouped report: `Docs/researches/groups/group-002778-8da6ed1f6986_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2059.h`
- Purpose: minimal public interface for 2059 radio handling: core-select constants, a few key register IDs, the per-channel table struct, and function prototypes.
- Important symbols: core selectors `R2059_C1/C2/C3/ALL`; a subset of calibration-related registers like `R2059_RCAL_CONFIG`, `R2059_RFPLL_MASTER`, `R2059_RCCAL_*`; `struct b43_phy_ht_channeltab_e_radio2059` stores one frequency’s radio and PHY programming values.
- Dependencies: `linux/types.h`; `phy_ht.h` for `struct b43_phy_ht_channeltab_e_phy`.
- Integration role: this header is the type bridge between generic HT PHY code and the 2059-specific table source in `radio_2059.c`.
- Risks: only a narrow subset of the 2059 register map is exposed here, so callers needing more symbols must reach elsewhere or hardcode values. That keeps the interface small but means the source file carries much of the practical knowledge.
- Study notes: the struct field names (`radio_syn16`, `radio_rxtx4a`, etc.) are symbolic by address rather than descriptive function, which hints the data was derived from dumps more than from a detailed public hardware spec.
