# Research: sources/bpf-next/include/linux/micrel_phy.h

Source group: `group-003784-d3637f64b641`
Grouped report: `Docs/researches/groups/group-003784-d3637f64b641_research.md`

## `sources/bpf-next/include/linux/micrel_phy.h`
Purpose: register/ID constant header for Micrel/Microchip Ethernet PHY drivers.

Important symbols/configuration:
- OUI and PHY ID macros (`MICREL_OUI`, `PHY_ID_*`) identify supported parts, including shared-ID caveats and undocumented variants.
- `MICREL_PHY_*` `dev_flags` bits expose board/driver quirks like 50 MHz clocking and errata handling.
- KSZ9021 extended-register constants and KSZ886X BMCR/control-register bit definitions provide symbolic access to vendor registers.

Dependencies/integration: pure macro header; meant to be included by PHY drivers and board code that compare IDs or manipulate vendor-specific registers.

Risks:
- Several IDs intentionally alias multiple chips; probe logic must not over-assume exact silicon from ID alone.
- Vendor register page/bit definitions are easy to misuse if caller does not switch the correct register space first.

Study notes: this is mostly a hardware taxonomy and register map fragment, not logic. Treat it as the canonical naming source for Micrel PHY constants.
