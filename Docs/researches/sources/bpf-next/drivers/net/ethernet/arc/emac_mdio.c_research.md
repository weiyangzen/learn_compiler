# Research: sources/bpf-next/drivers/net/ethernet/arc/emac_mdio.c

Source group: `group-002395-eb3be5e59b59`
Grouped report: `Docs/researches/groups/group-002395-eb3be5e59b59_research.md`

## `sources/bpf-next/drivers/net/ethernet/arc/emac_mdio.c`
- Purpose: ARC EMAC MDIO bus implementation for PHY register access and bus registration.
- Important symbols: `arc_mdio_complete_wait()` polls `R_STATUS & MDIO_MASK`; `arc_mdio_read()`/`arc_mdio_write()` program `R_MDIO`; `arc_mdio_reset()` toggles optional `phy-reset` GPIO; `arc_mdio_probe()`/`arc_mdio_remove()` own `mii_bus` lifetime.
- Dependencies: generic MDIO/of-MDIO APIs, GPIO descriptor API, and ARC register helpers/constants from `emac.h`.
- Integration role: generic EMAC core calls this to expose PHY management, optionally using a DT `mdio` child node or the MAC node itself for backward compatibility.
- Risks/study notes: timeout is effectively about 1 second (`40 * 25ms`); `phy-reset-duration` values over 1000 are forced to `1`, which looks like a likely clamp bug if the intent was “max 1s”; `bus->id` is set from the human-readable bus name, so uniqueness expectations are worth verifying.
