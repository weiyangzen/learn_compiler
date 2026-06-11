# Research: sources/bpf-next/drivers/net/dsa/hirschmann/hellcreek.h

Source group: `group-002365-8f2f2bff162d`
Grouped report: `Docs/researches/groups/group-002365-8f2f2bff162d_research.md`

## `sources/bpf-next/drivers/net/dsa/hirschmann/hellcreek.h`
- Purpose: private header for Hellcreek state, register definitions, per-port/per-PTP structures, and helper container macros.
- Important symbols/config:
  `struct hellcreek`, `struct hellcreek_port`, `struct hellcreek_port_hwtstamp`, `struct hellcreek_fdb_entry`, and devlink-region payload structs.
  Register and bitfield definitions cover switch control, VLAN/FDB, traffic gating, and PTP-adjacent control.
- Dependencies: DSA, workqueues, PTP clock kernel APIs, LED class, bitmap support, and platform data from `linux/platform_data/hirschmann-hellcreek.h`.
- Integration role: shared ABI between the core, PTP, and hardware timestamp modules.
- Risks:
  the macro `TR_EETCMD_EETSEC_MASK` uses `GEMASK(2, 0)` rather than `GENMASK(2, 0)`, a visible typo that is harmless only if never expanded.
  many register constants are raw halfword offsets; mixing base vs PTP base accessors would be easy when extending code.
- Study notes: understand the port numbering model here first: port 0 CPU, port 1 tunnel, user ports from 2 upward. That assumption shapes most logic in the C files.
