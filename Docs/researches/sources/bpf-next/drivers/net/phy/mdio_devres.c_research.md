# Research: sources/bpf-next/drivers/net/phy/mdio_devres.c

Source group: `group-002695-f903ce3afc91`
Grouped report: `Docs/researches/groups/group-002695-f903ce3afc91_research.md`

## `sources/bpf-next/drivers/net/phy/mdio_devres.c`
- Purpose: devres-managed wrappers for MDIO bus allocation and registration.
- Important symbols/config: `devm_mdiobus_alloc_size()`, `__devm_mdiobus_register()`, and `__devm_of_mdiobus_register()` plus internal `struct mdiobus_devres`.
- Dependencies: devres API, MDIO bus core, optional OF MDIO registration helpers.
- Integration role: lets platform drivers bind MDIO bus lifetime to parent device lifetime, avoiding manual unregister/free in remove paths.
- Risks: registration helpers require the bus to have already been allocated through the matching devres allocator; otherwise they warn and fail with `-EINVAL`.
- Study notes: this file is intentionally thin; the only real logic is pairing the free and unregister actions with the same stored `struct mii_bus *`.
