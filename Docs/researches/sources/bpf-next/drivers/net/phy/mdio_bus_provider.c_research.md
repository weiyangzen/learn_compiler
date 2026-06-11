# Research: sources/bpf-next/drivers/net/phy/mdio_bus_provider.c

Source group: `group-002695-f903ce3afc91`
Grouped report: `Docs/researches/groups/group-002695-f903ce3afc91_research.md`

## `sources/bpf-next/drivers/net/phy/mdio_bus_provider.c`
- Purpose: MDIO bus lifecycle/provider layer: alloc/register/free, bus/device matching, sysfs statistics exposure, bus scanning for C22/C45 PHYs, reset GPIO handling, and DT/fwnode linkage for discovered PHYs.
- Important symbols/config: `mdio_bus_class`, `mdio_bus_type`, sysfs stat attribute generators, `mdiobus_alloc_size()`, `__mdiobus_register()`, `mdiobus_unregister()`, `mdiobus_scan_*()`, `mdiobus_prevent_c45_scan()`, and OF helpers `of_mdiobus_find_phy()` / `of_mdiobus_link_mdiodev()`.
- Dependencies: bus/class/device core, GPIO reset, OF/fwnode helpers, `get_phy_device()`, `phy_device_register()`, and internal `mdio_map` ownership. Includes `phylib-internal.h`.
- Integration role: bus drivers call allocation/registration APIs here; auto-probing happens during `__mdiobus_register()`. The file also publishes aggregate/per-address statistics through sysfs for both bus devices and child MDIO devices.
- Risks: C45 scan can be intentionally skipped if certain Micrel C22 PHYs are present, because some mis-handle C45 transactions; that behavior can hide valid C45 devices on mixed buses. Error unwinding removes all discovered devices and may reassert reset GPIO. Bus state machine (`ALLOCATED/UNREGISTERED/REGISTERED/RELEASED`) is strict.
- Study notes: follow the state transitions first, then scan flow: optional bus reset GPIO, optional bus reset callback, C22 scan, optional C45 scan, then normal operation. The OF/swnode linking logic is important for auto-probed PHYs to still inherit firmware data.
