# Research: sources/bpf-next/drivers/net/phy/sfp-bus.c

Source group: `group-002702-ad9400fa6121`
Grouped report: `Docs/researches/groups/group-002702-ad9400fa6121_research.md`

## `sources/bpf-next/drivers/net/phy/sfp-bus.c`
Purpose: shared SFP bus coordinator between an SFP socket implementation and an upstream MAC/PHY consumer.
Important symbols/config: `struct sfp_bus` stores kref/list/fwnode identity, socket ops, upstream ops, attached PHY, start/registered state, and parsed `sfp_module_caps`; capability parsing lives in `sfp_module_parse_*()` and `sfp_select_interface()`.
Dependencies/integration: depends on `phylink` link mode helpers, firmware-node references (`sfp` phandle), rtnl for registration sequencing, and exported APIs such as `sfp_bus_find_fwnode()`, `sfp_bus_add_upstream()`, `sfp_register_socket()`, `sfp_add_phy()`, `sfp_module_insert()`.
Risks/study notes: registration completes only when both socket and upstream sides exist, so attach ordering matters; refcount/list lifetime is mutex-protected and subtle; capability inference is EEPROM-field driven and conservative when connector/compliance data are ambiguous.
