# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_ht.h

Source group: `group-002774-0b86aa7233cd`
Grouped report: `Docs/researches/groups/group-002774-0b86aa7233cd_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_ht.h`
Purpose: HT-PHY register definitions, small channel-table structs, and runtime state for `phy_ht.c`.

Important symbols/configuration:
- HT baseband/control registers like `B43_PHY_HT_BBCFG`, `B43_PHY_HT_CLASS_CTL`, `B43_PHY_HT_TSSIMODE`, `B43_PHY_HT_TXPCTL_*`, RSSI registers, RF sequence registers, AFE control registers.
- Bit definitions for classifier enable flags, TX power control enable bits, idle-TSSI/target-power field shifts, and RF sequence triggers.
- `struct b43_phy_ht_channeltab_e_phy` holds the per-channel PHY bandwidth register set.
- `struct b43_phy_ht` stores RF control snapshots, TX power control enable/index state, saved BB multipliers, and idle TSSI samples.

Dependencies:
- Includes `phy_common.h`; users also depend on radio/table headers for the rest of the HT programming model.

Integration role:
- Supplies the register ABI and runtime state block `dev->phy.ht`.
- Encodes the per-core power-control register layout consumed by `phy_ht.c`.

Risks:
- Register naming is good, but many fields still rely on undocumented semantics from vendor behavior.
- Runtime state is compact but partially cache-like (`tx_pwr_idx`, `bb_mult_save`), so stale values matter.

Study notes:
- This header is the minimum reference needed to follow `phy_ht.c`; most logic is register choreography against these symbols.
- The TX power control field macros are especially important for understanding HT power setup.
