## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`

This chunk is a data-heavy portion of the Realtek `rtw89` RTL8852A wireless driver table file. It contains register programming tables and transmit-power calibration/regulatory tables used by driver initialization and PHY/RF power management. The visible code is almost entirely `static const` data, not executable logic.

Important symbols visible:

- `rtw89_8852a_phy_nctl_regs[]`: array of `struct rtw89_reg2_def` register/value pairs. It programs PHY/NCTL-related registers, including large zero-filled address ranges from roughly `0x8d00` through `0x94bc`, followed by microcode-like packed values in the `0x8500` range.
- `rtw89_8852a_txpwr_byrate[]`: array of `struct rtw89_txpwr_byrate_cfg` entries. It defines per-rate transmit-power offsets or base values using compact packed constants such as `0x50505050`, `0x484c5050`, and `0x34383c40`.
- `_txpwr_track_delta_swingidx_*`: temperature/power tracking delta swing index tables for 2.4 GHz and 5 GHz, split by path/group suffixes such as `5ga`, `5gb`, `2ga`, `2gb`, CCK variants, and positive/negative compensation (`_p`, `_n`).
- `rtw89_8852a_txpwr_lmt_2g`: large multidimensional `s8` transmit-power limit table indexed by bandwidth, number of transmit chains, rate-section limit group, beamforming state, regulatory domain, and 2 GHz channel.
- `rtw89_8852a_txpwr_lmt_5g`: beginning of the analogous 5 GHz power limit table; the chunk ends mid-initializer.

Dependencies are mostly type and enum contracts defined elsewhere: `struct rtw89_reg2_def`, `struct rtw89_txpwr_byrate_cfg`, `DELTA_SWINGIDX_SIZE`, `RTW89_2G_BW_NUM`, `RTW89_5G_BW_NUM`, `RTW89_NTX_NUM`, `RTW89_RS_LMT_NUM`, `RTW89_BF_NUM`, `RTW89_REGD_NUM`, `RTW89_2G_CH_NUM`, `RTW89_5G_CH_NUM`, and regulatory-domain constants such as `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CHILE`, `RTW89_UKRAINE`, `RTW89_MEXICO`, `RTW89_CN`, `RTW89_QATAR`, and `RTW89_UK`.

The leading visible table fragment appears to be another register-programming sequence using sentinel/control-looking entries such as `0x80010000`, `0x90010001`, `0xA0000000`, `0xB0000000`, and repeated register writes to addresses like `0x033`, `0x03F`, `0x06E`, `0x06F`, `0x087`, and `0x0EF`. Because the chunk begins mid-array, its symbol name and exact consumer are not visible. The repeated patterns suggest conditional or band/channel/path-specific programming blocks, but the exact interpreter semantics are defined outside this chunk.

Integration role: these tables are likely consumed by generic `rtw89` table loaders and power-limit lookup code for RTL8852A. The register tables provide hardware bring-up/calibration state, while the power tables constrain per-rate and per-regulatory-domain transmit power. The multidimensional designated initializers make sparse regulatory tables explicit without procedural code.

Risks and maintenance concerns:

- The table shape is tightly coupled to enum order and dimension constants. Reordering `RTW89_*` enums or changing channel counts would silently reinterpret many entries unless all tables are regenerated together.
- Values like `127` appear frequently as a sentinel or maximum/default-like limit, but the chunk does not define its meaning.
- Large blocks of magic register values are opaque; mistakes are hard to review manually and require hardware validation.
- The visible 5 GHz table is truncated mid-entry, so no complete assessment of its coverage is possible from this chunk.
- Sparse designated initializers mean unspecified entries become zero; for power limits, zero may be meaningful and could differ from an intentional “unset” sentinel.

Study notes:

- Treat this file as hardware calibration/regulatory data, not algorithmic code.
- When tracing behavior, start from the loader functions that consume `rtw89_reg2_def`, `rtw89_txpwr_byrate_cfg`, and `rtw89_8852a_txpwr_lmt_*`.
- For regulatory analysis, decode indices in order: bandwidth -> NTX -> rate section -> beamforming -> regulatory domain -> channel.
- For ABI/binary-tooling work, the main concern is preserving array dimensions, signed `s8` interpretation, designated initializer indices, and packed 32-bit register/value constants exactly.
