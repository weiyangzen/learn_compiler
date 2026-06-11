# Research: sources/bpf-next/include/linux/sfp.h

Source group: `group-003811-ff700a36cf12`
Grouped report: `Docs/researches/groups/group-003811-ff700a36cf12_research.md`

## `sources/bpf-next/include/linux/sfp.h`
- Purpose: SFP/SFF module identification, diagnostics, capability parsing, and upstream bus API for pluggable optics/copper modules.
- Important symbols: packed EEPROM layouts `struct sfp_eeprom_base`, `sfp_eeprom_ext`, `sfp_eeprom_id`, `sfp_diag`; large enums for SFF-8024 IDs, connectors, encodings, EEPROM offsets, diagnostics bits; `struct sfp_module_caps`; `struct sfp_upstream_ops`.
- Dependencies/configuration: depends on PHY/ethtool networking types and endian-bitfield layout macros; runtime API is gated by `CONFIG_SFP`, with `-EOPNOTSUPP`/`NULL` stubs otherwise.
- Integration role: SFP socket drivers expose an `sfp_bus`; upstream MAC/PHY drivers attach with `sfp_bus_add_upstream()`, receive module lifecycle callbacks, and query EEPROM/capabilities through exported helpers.
- Risks: ABI-sensitive packed structs and endian-specific bitfields must match SFF layouts exactly; consumers must not treat `may_have_phy` as definitive presence of a PHY.
- Study notes: this header mixes raw wire-format definitions with higher-level bus operations, so it is both a binary layout contract and a subsystem integration surface.
