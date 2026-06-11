# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2056.h

Source group: `group-002778-8da6ed1f6986`
Grouped report: `Docs/researches/groups/group-002778-8da6ed1f6986_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2056.h`
- Purpose: register map and channel-table ABI for Broadcom 2056 N-PHY radio support. This header is mostly hardware address constants plus the `b43_nphy_channeltab_entry_rev3` layout used during channel switches.
- Important symbols: bank selectors `B2056_SYN/TX0/TX1/RX0/RX1/ALLTX/ALLRX`; hundreds of per-block register offsets for SYN, TX, and RX paths; power/control bit masks like `B2056_LNA1_A_PU`, `B2056_MIXA_PU_GM`, `B2056_VCM_MASK`; exported APIs `b2056_upload_inittabs`, `b2056_upload_syn_pll_cp2`, `b43_nphy_get_chantabent_rev3`.
- Dependencies: `linux/types.h` for `u8/u16`; `tables_nphy.h` for `struct b43_phy_n_sfo_cfg`; forward use of `struct b43_wldev` from implementation units.
- Integration role: this is the shared contract between radio programming code and channel-switch logic. The `b43_nphy_channeltab_entry_rev3` packs both radio writes and PHY-side bandwidth/SFO values for a single frequency entry.
- Risks: the file visibly contains a full duplicate copy of most macro definitions, which is easy to desynchronize and suggests source-generation or merge hygiene issues. Many names are reserved-address placeholders, so misusing them in code is hard to review semantically.
- Study notes: read this as a hardware namespace map, not logic. The useful structure is the grouping: synthesizer setup first, then per-core TX/RX tune fields, then the rev3 channel-table struct that names which registers actually vary per frequency.
