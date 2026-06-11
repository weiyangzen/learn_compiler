# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2059.c

Source group: `group-002778-8da6ed1f6986`
Grouped report: `Docs/researches/groups/group-002778-8da6ed1f6986_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2059.c`
- Purpose: init data and per-channel lookup table for the 2059 HT-PHY radio, plus upload/lookup helpers.
- Important symbols/configuration: `r2059_phy_rev1_init` is the only init table present; `RADIOREGS` and `PHYREGS` macros pack register/PHY values into `struct b43_phy_ht_channeltab_e_radio2059`; `b43_phy_ht_channeltab_radio2059` spans 2.4 GHz and 5 GHz channels.
- Dependencies: `b43.h` and `radio_2059.h`; `b43_radio_write`, `B43_WARN_ON`, `ARRAY_SIZE`; the struct embeds `struct b43_phy_ht_channeltab_e_phy` from `phy_ht.h` via the header.
- Integration role: `r2059_upload_inittabs()` applies early radio setup for PHY rev 1 and writes to all cores via `R2059_ALL | table[0]`. `b43_phy_ht_get_channeltab_e_r2059()` is the frequency-to-entry selector used by HT channel-switch code.
- Risks: only PHY rev 1 is supported in this file. The large channel table includes an explicit TODO that channels 12 and 13 are from an old 5.x driver and outdated versus the newer MMIO dump provenance, so those entries are lower-confidence.
- Study notes: compared with 2057, the table schema is smaller and more HT-specific. The all-core write in init suggests the register addressing model includes a core-select prefix rather than separate duplicated register names.
