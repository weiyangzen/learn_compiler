# Research: sources/bpf-next/include/linux/platform_data/dsa.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/dsa.h`
- Legacy platform-data description for Distributed Switch Architecture switch chips.
- Important symbols: `DSA_MAX_PORTS` and `struct dsa_chip_data` with per-port `netdev` references, `eeprom_len`, and `port_names`.
- Dependency is only forward-declared `struct device`.
- Integration role: tells a DSA switch driver how ports are wired and which ports are CPU links, DSA links, user ports, or unused.
- Risks/study notes: semantics are string-based (`"cpu"`, `"dsa"`, `NULL`, others), which is flexible but brittle compared with structured descriptions. Port count is fixed at 12 here.
