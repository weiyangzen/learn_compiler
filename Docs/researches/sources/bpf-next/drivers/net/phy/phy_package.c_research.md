# Research: sources/bpf-next/drivers/net/phy/phy_package.c

Source group: `group-002700-9e49d97f929e`
Grouped report: `Docs/researches/groups/group-002700-9e49d97f929e_research.md`

## `sources/bpf-next/drivers/net/phy/phy_package.c`
- Purpose: shared-state support for multi-PHY packages, including package-relative register access and package-scoped private storage.
- Important symbols/config: private `struct phy_package_shared`; accessors `phy_package_get_node`, `phy_package_get_priv`; package-relative IO `__phy_package_read/write` and `__phy_package_read/write_mmd`; once-only flags `phy_package_init_once`, `phy_package_probe_once`; membership APIs `phy_package_join`, `of_phy_package_join`, `phy_package_leave`, and devm variants.
- Dependencies: `mii_bus->shared[]` and `shared_lock`; OF parent node parsing for `ethernet-phy-package`; MMD helpers from `phy-core.c`.
- Integration role: gives PHY drivers a safe way to coordinate siblings in a multi-port package and access shared/global registers through a chosen base address.
- Risks: shared `priv` is explicitly caller-synchronized; package-relative helpers assume the whole package uses the same Clause 22 vs Clause 45 access model; `base_addr` bounds are enforced but offset misuse still surfaces as IO errors.
- Study notes: `phy_package_join()` keys purely by bus-local base address, so all package members must use the same cookie and `priv_size`.
