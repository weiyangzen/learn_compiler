# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_hw.h

Source group: `group-002543-3a4bcb7703a1`
Grouped report: `Docs/researches/groups/group-002543-3a4bcb7703a1_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_hw.h`
- Purpose: public hardware API and enum catalog for the Prestera firmware-facing layer.
- Important symbols/config: enumerates accept-frame types, FDB flush modes, MAC/link/FEC/port types, STP states, policer types, CPU-code counter types, vTCAM direction, and counter clients; declares all `prestera_hw_*` entry points.
- Dependencies: includes Linux types and `prestera_acl.h`; forward-declares many Prestera core structs.
- Integration role: central contract used across main, devlink, ethtool, router, ACL, and other subsystems to talk to firmware without exposing message layouts.
- Risks: header declares functions like `prestera_hw_port_mtu_get()` / `prestera_hw_port_mac_get()` that are not implemented in the visible `.c` chunk, so completeness depends on unseen code or dead declarations.
- Study notes: the enum values are consumed directly by table-driven code in `prestera_ethtool.c` and message constructors in `prestera_hw.c`, so they are part of the internal ABI.
