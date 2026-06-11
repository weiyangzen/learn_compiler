# Research: sources/bpf-next/drivers/usb/gadget/legacy/ether.c

Source group: `group-003420-38763599e2b9`
Grouped report: `Docs/researches/groups/group-003420-38763599e2b9_research.md`

## `sources/bpf-next/drivers/usb/gadget/legacy/ether.c`
- Purpose: legacy Ethernet gadget frontend that can assemble ECM, CDC subset (`geth`), EEM, and optionally RNDIS configurations depending on hardware support and config/module parameters.
- Important symbols/config: `has_rndis()`, `use_eem` module parameter, `eth_bind()`, `eth_do_config()`, `rndis_do_config()`; device IDs change based on chosen protocol set.
- Dependencies/integration: function instances come from `"ecm"`, `"geth"`, `"eem"`, `"rndis"`; networking options are pushed into the selected net backend with `gether_set_*`.
- Risks: protocol selection is split across build config, runtime module param, and `can_support_ecm()` hardware check; when RNDIS is enabled, configuration ordering matters and RNDIS must be config 2 first for host compatibility.
- Study notes: this file is the main policy switchboard for USB Ethernet gadget modes, while the packet logic lives in the underlying function libraries.
