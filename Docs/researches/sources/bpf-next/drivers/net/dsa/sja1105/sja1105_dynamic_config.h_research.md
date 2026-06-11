# Research: sources/bpf-next/drivers/net/dsa/sja1105/sja1105_dynamic_config.h

Source group: `group-002376-735ff7cf043f`
Grouped report: `Docs/researches/groups/group-002376-735ff7cf043f_research.md`

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_dynamic_config.h`
Purpose: declares the dynamic-config interface types shared across the driver.

Important symbols/configuration: `SJA1105_SEARCH` is the sentinel index for search-based reads; `struct sja1105_dynamic_table_ops` defines the per-table contract (`entry_packing`, `cmd_packing`, `max_entry_count`, `packed_size`, `addr`, `access`); `struct sja1105_mgmt_entry` is the unpacked management-route payload shape; extern declarations expose the three family-specific ops tables.

Dependencies: includes `sja1105.h` and `linux/packing.h`; function pointers depend on the opaque `struct sja1105_dyn_cmd` defined in the `.c` file.

Integration role: this header is the shared ABI between dynamic-config implementation and callers such as the main driver, FDB/VLAN code, and management-route transmit code.

Risks: the header intentionally hides `struct sja1105_dyn_cmd`, so packer callbacks are only usable through the declared interface. `sja1105_mgmt_entry` shape must stay aligned with the packing implementations in `sja1105_dynamic_config.c`.

Study notes: treat `struct sja1105_dynamic_table_ops` as the central descriptor for all runtime-reconfigurable blocks.
