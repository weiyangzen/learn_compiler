# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_a.h

Source group: `group-002773-8c694b8dbd75`
Grouped report: `Docs/researches/groups/group-002773-8c694b8dbd75_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_a.h`
Purpose: register map and table identifiers for the legacy OFDM/A-PHY path.

Important symbols/configuration:
- Defines A-PHY register addresses via `B43_PHY_OFDM(...)`, including baseband config, CRS thresholds, gain/clip controls, antenna diversity controls, TSSI/power-related registers, and OFDM table I/Q/data control registers.
- Table-selection macros (`B43_OFDMTAB`, `B43_OFDMTAB_*`) encode table number plus offset for AGC, gain, RSSI, noise scale, DAC/DC, and other opaque firmware-era tables.
- Exposes OFDM table access API: `b43_ofdmtab_read16/write16/read32/write32`.

Dependencies/integration:
- Builds on routing/register macros from `phy_common.h`.
- Intended for PHY-specific implementations that need symbolic access to OFDM/A-PHY registers and hardware tables.

Risks:
- Many names are marked `FIXME`/`TODO rename`, so semantic meaning is incomplete; consumers may depend on reverse-engineered behavior rather than authoritative documentation.
- These constants are hardware-ABI definitions; incorrect offsets or table IDs would directly corrupt PHY programming.

Study notes:
- This file is declarative, not behavioral. Its value is in grouping register semantics and table namespaces for later PHY code review.
