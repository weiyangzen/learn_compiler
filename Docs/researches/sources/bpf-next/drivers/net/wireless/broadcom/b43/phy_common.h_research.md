# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_common.h

Source group: `group-002773-8c694b8dbd75`
Grouped report: `Docs/researches/groups/group-002773-8c694b8dbd75_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_common.h`
Purpose: shared PHY API and data model for all b43 PHY backends.

Important symbols/configuration:
- Register-routing macros (`B43_PHY_CCK/N/OFDM/EXTG`, `B43_PHYROUTE_*`) define how logical register numbers map onto hardware spaces.
- Version masks (`B43_PHYVER_*`) and `B43_MAX_WRITES_IN_ROW` support backend probing and PCI write throttling.
- Key enums: `b43_interference_mitigation`, antenna identifiers, `b43_txpwr_result`, and `b43_phy_txpower_check_flags`.
- `struct b43_phy_operations` is the core backend contract, spanning allocation/init, register I/O, radio control, channel switching, RX antenna, interference mitigation, TX power, and periodic work.
- `struct b43_phy` stores the active backend pointer, per-family private union, capability flags, mode/channel/version/radio metadata, TX power state, and debug lock flags.

Dependencies/integration:
- Used by `phy_common.c` and all PHY-family implementations; `main.c` also consumes fields such as `supports_2ghz`, `supports_5ghz`, `gmode`, `radio_on`, `desired_txpower`, and `channel`.
- The union includes visible private-state pointers for G/N/LP/HT/LCN/AC PHYs.

Risks:
- The ops contract marks many callbacks “must not be NULL”, but that is only documented here; violations are detected later at runtime.
- The shared `struct b43_phy` mixes hardware description, live state, and debug bookkeeping, so partial initialization can be fragile during probe/restart paths.

Study notes:
- This header is the architectural key to the PHY subsystem. Understanding `struct b43_phy_operations` and `struct b43_phy` makes the rest of the PHY code much easier to follow.
- Comments are unusually informative here and effectively define expected backend semantics and sleeping/locking assumptions.
