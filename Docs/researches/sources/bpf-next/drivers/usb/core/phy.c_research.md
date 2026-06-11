# Research: sources/bpf-next/drivers/usb/core/phy.c

Source group: `group-003405-8fc9e7817a94`
Grouped report: `Docs/researches/groups/group-003405-8fc9e7817a94_research.md`

## `sources/bpf-next/drivers/usb/core/phy.c`
- Purpose: aggregates one or more generic PHY instances behind a single “USB roothub PHY” wrapper so host-controller code can manage them in lockstep.
- Important symbols: allocation helpers `usb_phy_roothub_alloc()` and `usb_phy_roothub_alloc_usb3_phy()`, lifecycle/power/mode APIs `usb_phy_roothub_init()/exit()/set_mode()/calibrate()/power_on()/power_off()/suspend()/resume()`, and connect notifications.
- Dependencies: generic PHY framework, DT `phys`/`phy-names`, devm allocation, list management. It prefers named `usb2-phy` / `usb3-phy` when present, otherwise iterates all PHY phandles by index.
- Integration role: host controllers can treat a set of PHYs as one unit during probe, runtime PM, and link state transitions.
- Risks: some operations fail-fast on the first PHY error; only `init` and `power_on` perform reverse-order rollback. `usb_phy_roothub_alloc_usb3_phy()` intentionally returns `NULL` in several “not applicable” cases, so callers must distinguish `NULL` from `ERR_PTR`.
- Study notes: the wrapper struct is reused both as list head owner and list node container; read it as “one list node per PHY, plus a top-level node used only for its `list` head”.
