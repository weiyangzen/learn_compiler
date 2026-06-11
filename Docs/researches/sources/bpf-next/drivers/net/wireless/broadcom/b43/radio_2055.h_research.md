# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2055.h

Source group: `group-002777-719a6b959a3d`
Grouped report: `Docs/researches/groups/group-002777-719a6b959a3d_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2055.h`
Purpose: register namespace and type declarations for the 2055 radio plus public APIs for init-table upload and channel-table lookup.

Important symbols/configuration: defines the 2055 radio register addresses (`B2055_*`) with per-core RX/TX/baseband naming. `struct b43_nphy_channeltab_entry_rev2` documents the exact contents of each channel-table row: channel/frequency, unknown field `unk2`, 22 radio-programming bytes, and PHY-side `struct b43_phy_n_sfo_cfg phy_regs`.

Dependencies: includes `linux/types.h` and `tables_nphy.h`; forward references `struct b43_wldev` in function prototypes.

Integration role: consumers use this header to interpret channel-table data and call `b2055_upload_inittab` / `b43_nphy_get_chantabent_rev2`. It is the schema backing the large static tables in `radio_2055.c`.

Risks: this is a low-level ABI header for magic register indices; any mismatch with the data table order or with actual silicon meaning would corrupt programming. The presence of `unk2` shows incomplete semantic documentation.

Study notes: this header is the legend for `radio_2055.c`. Read it alongside the macros there to decode which tuning byte controls PLL, VCO, LGBUF, RX RF, or TX trim state.
