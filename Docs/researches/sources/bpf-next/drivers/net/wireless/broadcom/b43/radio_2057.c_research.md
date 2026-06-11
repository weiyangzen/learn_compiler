# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2057.c

Source group: `group-002778-8da6ed1f6986`
Grouped report: `Docs/researches/groups/group-002778-8da6ed1f6986_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/radio_2057.c`
- Purpose: static init tables and channel-frequency lookup tables for radio 2057 across several PHY/radio revision pairings, plus helpers to upload init values and resolve a channel-table entry.
- Important symbols/configuration: revision-specific init arrays `r2057_rev4_init`, `r2057_rev5_init`, `r2057_rev5a_init`, `r2057_rev7_init`, `r2057_rev9_init`, `r2057_rev14_init`; helper macros `RADIOREGS7`, `RADIOREGS7_2G`, `PHYREGS` build struct initializers; channel tables are split by compatible PHY/radio combinations.
- Dependencies: `b43.h` for device/PHY types, `b43_radio_write`, `B43_WARN_ON`, `ARRAY_SIZE`; `radio_2057.h` for struct definitions; `phy_common.h` for shared PHY interfaces.
- Integration role: `r2057_upload_inittabs()` chooses a revision table from `phy->rev` and `phy->radio_rev` and programs raw radio registers. `r2057_get_chantabent_rev7()` maps a requested frequency to the correct struct type (`rev7` full 2G/5G or `rev7_2g`) so higher-level channel-switch code can emit register writes and PHY config.
- Risks: supported combinations are sparse and silent gaps exist; unsupported pairings leave `table` unset until `B43_WARN_ON(!table)`. Some tables are annotated as extracted from vendor MMIO dumps, with one rev8 table commented out as uncertain, so provenance is partly empirical rather than derived from public spec.
- Study notes: the channel tables encode device tuning policy. 2.4 GHz entries mainly vary PLL/MMD values and a few gain/tune bytes gradually across channels; 5 GHz entries change a broader set of TX/RX path tuning fields. The split between `rev7` and `rev7_2g` mirrors hardware/firmware families that either support full dual-band per-entry tuning or 2.4 GHz-only subsets.
