# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_ac.h

Source group: `group-002773-8c694b8dbd75`
Grouped report: `Docs/researches/groups/group-002773-8c694b8dbd75_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_ac.h`
Purpose: AC-PHY register definitions and the type declaration for AC-specific PHY private state.

Important symbols/configuration:
- Register constants cover baseband/band/table access (`B43_PHY_AC_BBCFG`, `B43_PHY_AC_BANDCTL`, `B43_PHY_AC_TABLE_*`), classifier control, bandwidth-related registers, RF control, and per-core clip-disable registers.
- Bit definitions like `B43_PHY_AC_BBCFG_RSTCCA`, `B43_PHY_AC_BANDCTL_5GHZ`, and `B43_PHY_AC_CLASSCTL_*` document intended control flags.
- `struct b43_phy_ac` is currently empty.
- Declares `extern const struct b43_phy_operations b43_phyops_ac`.

Dependencies/integration:
- Includes `phy_common.h` and plugs into the generic `struct b43_phy` union declared there.
- Used by `phy_ac.c` for the AC ops implementation.

Risks:
- Empty private state plus a short register list suggests early-stage or partial AC support.
- The register map is low-level and hardware-specific; missing semantic comments for many fields limits safe extension.

Study notes:
- Pair this file with `phy_ac.c`: the header shows the register surface area intended for future AC work, while the C file shows only a thin implementation currently wired up.
