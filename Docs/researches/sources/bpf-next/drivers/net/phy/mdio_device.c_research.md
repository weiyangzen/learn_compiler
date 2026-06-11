# Research: sources/bpf-next/drivers/net/phy/mdio_device.c

Source group: `group-002695-f903ce3afc91`
Grouped report: `Docs/researches/groups/group-002695-f903ce3afc91_research.md`

## `sources/bpf-next/drivers/net/phy/mdio_device.c`
- Purpose: framework for non-PHY `mdio_device` objects and common MDIO driver registration, including optional reset GPIO/reset-controller handling.
- Important symbols/config: `mdio_device_create/register/remove/free`, `mdiobus_register_device()/mdiobus_unregister_device()`, `mdio_device_reset()`, per-device reset-property parsing in `mdio_device_register_reset()`, and generic bus callbacks `mdio_probe/remove/shutdown`.
- Dependencies: MDIO bus core, reset controller API, GPIO consumer API, firmware property reads for `reset-assert-us` / `reset-deassert-us`, and `mdio_bus_type`. Internal helpers come from `phylib-internal.h`.
- Integration role: wraps `struct device` creation and MDIO bus insertion for MDIO-managed devices. For PHY-flagged MDIO devices, registration asserts reset before probe and deasserts on probe entry.
- Risks: reset sequencing is stateful (`reset_state`) and shared across GPIO/reset-controller paths; wrong delays can break bring-up. `mdiobus_register_device()` only checks `mdio_map[addr]`, so address uniqueness is the main guard.
- Study notes: probe/remove policy is symmetrical: assert reset before binding, deassert for probe, reassert on probe failure or remove. This file is mostly infrastructure, not PHY behavior.
