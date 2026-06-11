# Research: sources/bpf-next/drivers/net/phy/phylib.h

Source group: `group-002700-9e49d97f929e`
Grouped report: `Docs/researches/groups/group-002700-9e49d97f929e_research.md`

## `sources/bpf-next/drivers/net/phy/phylib.h`
- Purpose: small public phylib helper header for PHY-package operations and raw MMD/package register access.
- Important symbols/config: package APIs `phy_package_*`, `devm_*`, package-relative MMD/register accessors, and `mmd_phy_read/write`.
- Dependencies: implemented by `phy_package.c` and `phy-core.c`; relies on caller already having kernel type context for `u32`, `u16`, `size_t`, and device structs.
- Integration role: exposes reusable helper APIs to PHY drivers that need shared package state or direct MMD access outside the rest of phylib internals.
- Risks: these are low-level helpers; locking and calling-context rules come from the underlying MDIO helpers rather than this header.
- Study notes: this header is intentionally narrow, which makes it a good index of phylib functionality explicitly offered to external PHY-driver code in this subset.
