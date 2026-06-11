# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/ppr.c

Source group: `group-002777-719a6b959a3d`
Grouped report: `Docs/researches/groups/group-002777-719a6b959a3d_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/ppr.c`
Purpose: power-per-rate utility layer for building and modifying per-rate transmit power tables, including SPROM-derived maxima.

Important symbols/configuration: `ppr_for_each_entry` flattens the union-backed table for generic operations. Simple transforms are `b43_ppr_clear`, `b43_ppr_add`, `b43_ppr_apply_max`, `b43_ppr_apply_min`, and `b43_ppr_get_max`. `b43_ppr_load_max_from_sprom` is the substantive routine: it selects SPROM fields by `enum b43_band`, computes base max power from both cores, subtracts per-rate offsets, and fills CCK/OFDM/MCS arrays; N-PHY rev `>= 3` gets extra CDD/STBC reductions.

Dependencies: includes `ppr.h` and `b43.h`; relies on `struct ssb_sprom`, `struct b43_phy`, `enum b43_band`, kernel helpers like `min/max/clamp_val`, and visible PHY type checks against `B43_PHYTYPE_N`.

Integration role: feeds TX power control and calibration code with bounded per-rate limits sourced from board data. The `b43_phy_n` state in `phy_n.h` embeds a `b43_ppr`, so this module likely supports N-PHY power logic directly.

Risks: SPROM bitfield extraction is dense and band-specific; any wrong nibble selection or unit misunderstanding propagates into all power limits. The code only populates visible rate groups here; behavior for other modulation/bandwidth combinations must come from elsewhere.

Study notes: treat all values as qdbm per the header. The function is easiest to understand as “choose band block, derive `maxpwr`, then fill arrays by subtracting 4-bit half-dB-ish offsets times two”.
