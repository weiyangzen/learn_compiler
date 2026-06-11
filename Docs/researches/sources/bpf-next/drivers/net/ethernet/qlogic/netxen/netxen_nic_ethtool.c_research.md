# Research: sources/bpf-next/drivers/net/ethernet/qlogic/netxen/netxen_nic_ethtool.c

Source group: `group-002612-ae69d9cceeb1`
Grouped report: `Docs/researches/groups/group-002612-ae69d9cceeb1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/netxen/netxen_nic_ethtool.c`
- Purpose: NetXen ethtool implementation for metadata, link settings, register dumps, EEPROM reads, ring sizing, pause settings, self-tests, driver stats, WoL, interrupt coalescing, and firmware dump control/extraction.
- Important symbols: `netxen_nic_gstrings_stats`, `netxen_nic_get_link_ksettings`, `netxen_nic_get_regs`, `netxen_nic_set_ringparam`, `netxen_set_intr_coalesce`, dump helpers, and exported `netxen_nic_ethtool_ops`.
- Dependencies: adapter state from `netxen_nic.h`, register macros from `netxen_nic_hdr.h`, EEPROM/flash helpers, context reset helper, and firmware control helpers like `nx_fw_cmd_set_gbe_port`.
- Integration role: primary userspace control/observability surface. It consumes driver stats, live CRB/MMIO state, and minidump support established in the context code.
- Risks: board- and revision-specific branches are dense, so unsupported board IDs fail noisily; stats use offset/size table reads into `struct netxen_adapter`; firmware dump controls accept magic numeric flags that can trigger reset/dump behavior from userspace.
- Study notes: link mode reporting is not generic; it maps board IDs, module types, and live link-event state into ethtool semantics. Dump data is single-consumption because the capture buffer is freed after extraction.
