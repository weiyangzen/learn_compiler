# Research: sources/bpf-next/include/linux/pcs-rzn1-miic.h

Source group: `group-003796-f0493b2b8916`
Grouped report: `Docs/researches/groups/group-003796-f0493b2b8916_research.md`

## `sources/bpf-next/include/linux/pcs-rzn1-miic.h`
Minimal public API for the Renesas RZ/N1 MIIC PCS provider.

- Important symbols/configuration:
  - `miic_create(struct device *dev, struct device_node *np)` returns `struct phylink_pcs *`.
  - `miic_destroy(struct phylink_pcs *pcs)` tears it down.
  - Only forward declarations are used; no local includes, so this header intentionally keeps coupling low.

- Dependencies:
  - Depends on surrounding compilation unit to provide `struct device`, `struct phylink_pcs`, and device-tree types via other includes.
  - DT-centric construction is visible through the `device_node *np` argument.

- Integration role:
  - Gives MAC/platform drivers a stable entry point for binding to the RZ/N1 MIIC PCS implementation through phylink.

- Risks:
  - Sparse declarations mean compile users must include the right prerequisite headers themselves; include-order mistakes are possible.
  - DT node is mandatory in the signature; there is no alternate MDIO/fwnode constructor visible here.

- Study notes:
  - Compared with `pcs-lynx.h` and `pcs-xpcs.h`, this is the most specialized PCS header in the set.
  - The API suggests a single implementation path tied to platform/DT description rather than a reusable bus abstraction.
