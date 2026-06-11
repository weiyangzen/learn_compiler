# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_dsa.h

Source group: `group-002543-3a4bcb7703a1`
Grouped report: `Docs/researches/groups/group-002543-3a4bcb7703a1_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_dsa.h`
- Purpose: defines the DSA header abstraction consumed by parse/build helpers.
- Important symbols: `PRESTERA_DSA_HLEN` is 16 bytes; `enum prestera_dsa_cmd`; `struct prestera_dsa_vlan`; `struct prestera_dsa`.
- Dependencies: only Linux basic types.
- Integration role: stable internal representation for DSA-tagged packet metadata passed between hardware-facing RX/TX code and higher layers.
- Risks: no validation helpers here; callers must ensure buffers are at least `PRESTERA_DSA_HLEN`.
- Study notes: `cpu_code` is preserved in the parsed struct, which links directly to devlink trap reporting logic elsewhere.
