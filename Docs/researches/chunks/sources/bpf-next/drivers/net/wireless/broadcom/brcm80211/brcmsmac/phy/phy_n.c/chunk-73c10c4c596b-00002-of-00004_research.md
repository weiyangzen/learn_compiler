## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_n.c`

This chunk is almost entirely N-PHY hardware data: per-channel radio programming tables, default radio register tables, transmit power control gain ladders, IQ calibration gain parameters, and PAPD gain correction/scaling tables for Broadcom 2055/2056/2057 radio revisions.

Important visible symbols include channel tables such as `chan_info_nphyrev7_2057_rev4`, `chan_info_nphyrev8_2057_rev5`, `chan_info_nphyrev9_2057_rev5v1`, `chan_info_nphyrev8_2057_rev7`, and `chan_info_nphyrev8_2057_rev8`. These map channel numbers and center frequencies to long sequences of radio/PHY tuning constants. Several tables include both 5 GHz channels and 2.4 GHz channels, with special half-step entries like channels `145`, `147`, etc. at 5725/5735 MHz.

The register initialization tables use `struct radio_regs` or `struct radio_20xx_regs`: `regs_2055`, `regs_SYN_2056*`, `regs_TX_2056*`, `regs_RX_2056*`, and `regs_2057_rev*`. The `0xFFFF` entry is a sentinel, so any consumer likely iterates until that marker. The final fields appear to distinguish normal default values from override/calibration-sensitive entries, but the meaning is only inferable from the struct definitions outside this chunk.

Calibration and power-control data includes `nphy_def_lnagains`, `nphy_lnagain_est0/1`, `tbl_iqcal_gainparams_nphy`, `nphy_tpc_txgain`, `nphy_tpc_loscale`, many `nphy_tpc_txgain_ipa*` variants, PAPD gain deltas, PAD/PGA code lists, and `nphy_papd_scaltbl`. These tables are selected by band, radio revision, internal/external PA path, and calibration mode.

Dependencies visible in this chunk are Linux integer typedefs (`u8`, `u16`, `u32`, `s8`, `s16`, `s32`), struct definitions for channel/register records, and `NPHY_IQCAL_NUMGAINS`. The file depends heavily on exact struct layout: positional initializers make field order ABI-like within the driver source.

Integration role: these tables are firmware-adjacent hardware programming data used by N-PHY channel setup, radio initialization, IQ calibration, transmit power control, and PAPD compensation. They are static in the driver object and not an exported ABI, but binary layout still matters because table consumers likely index fixed fields.

Risks: nearly all values are magic hardware constants with no local validation. Off-by-one selection, missing sentinel entries, wrong radio revision table, or changing `const`/array dimensions can silently misprogram RF hardware. Several tables are duplicated with small per-revision differences, making copy/paste drift likely. Some arrays are mutable `static` rather than `static const`, which increases accidental-write risk unless later code intentionally patches them.
