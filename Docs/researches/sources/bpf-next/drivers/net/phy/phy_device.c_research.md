# Research: sources/bpf-next/drivers/net/phy/phy_device.c

Source group: `group-002700-9e49d97f929e`
Grouped report: `Docs/researches/groups/group-002700-9e49d97f929e_research.md`

## `sources/bpf-next/drivers/net/phy/phy_device.c`
- Purpose: lifecycle backbone for PHY devices: discovery, ID probing, registration, probe/remove, attach/detach, PM, fixups, generic PHY support, sysfs, LEDs, SFP, port modeling, and module init/exit.
- Important symbols/config: init-time feature masks like `phy_basic_features`, `phy_gbit_features`, `phy_eee_cap*`; fixup registry `phy_register_fixup_*`; discovery/creation `get_phy_device`, `phy_device_create`, `phy_device_register/remove`; attach flow `phy_connect*`, `phy_attach_direct`, `phy_detach`; probe flow `phy_probe`; generic drivers `genphy_driver`, `genphy_c45_driver`; generic helpers `genphy_*`; module setup `phy_init`/`phy_exit`.
- Dependencies: MDIO bus/class registration; DT/ACPI/fwnode APIs; SFP bus integration; PHY LED and trigger subsystems; link topology tracking; PSE and timestamping hooks; many generic Clause 22/45 helpers.
- Integration role: this file effectively instantiates phylib as a kernel subsystem and defines most exported driver-facing APIs for creating, attaching, and operating PHYs.
- Risks: attach/detach paths have nontrivial module/device refcount ownership; PM logic depends on correct state-machine usage and IRQ suspend flags; Clause 22 probing can intentionally fall back to Clause 45 when ID `0` is returned; port/SFP/LED setup introduces multiple cleanup/error paths.
- Study notes: `phy_probe()` is the best single walkthrough of PHY initialization policy; `phy_attach_direct()` shows how generic-driver fallback, supported-mode setup, sysfs links, and runtime PM all meet.
