# Research: sources/bpf-next/include/soc/mscc/ocelot_ana.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/mscc/ocelot_ana.h`
- Purpose: register field map for the Ocelot ANA block, covering MAC/VLAN learning, flooding, stream filtering, policing, CPU forwarding, PTP-facing ingress config, and per-port classification knobs.
- Important symbols: dense `BIT()`/`GENMASK()` helpers for ANA registers such as `ANA_TABLES_MACACCESS_*`, `ANA_PORT_*`, `ANA_CPUQ_*`, `ANA_POL_*`; command enums are encoded as macros like `MACACCESS_CMD_*`, `SFIDACCESS_CMD_*`, VLAN table commands, and per-register stride constants like `*_RSZ`/`*_GSZ`.
- Dependencies: relies on kernel bitfield macros being available through includers; no direct includes here, so users must already have `BIT`/`GENMASK` definitions in scope.
- Integration role: this is the ABI description layer used by switch driver code to compose raw register values for ANA MMIO/regmap access; it is not executable logic by itself.
- Risks: no typing or validation around field widths, many overlapping/tightly packed encodings, and a few areas with near-duplicate names make accidental wrong-mask/wrong-shift usage easy; comments are minimal, so semantic intent must be recovered from hardware docs or call sites.
- Study notes: group the file mentally by function: learning/table access, stream/TSN tables, per-port VLAN/QoS/VCAP/CPU forwarding, policing, and queue/CPU classification.
