# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpsw-cmd.h

Source group: `group-002452-2ba28b968c42`
Grouped report: `Docs/researches/groups/group-002452-2ba28b968c42_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpsw-cmd.h`
- Purpose: MC command ABI for the DPAA2 L2 switch object (DPSW), covering object lifecycle, IRQs, VLAN/FDB/ACL/control-if/link operations, and attribute responses.
- Important symbols: version macros `DPSW_CMD_ID/DPSW_CMD_V2`, command IDs, bitfield helpers `dpsw_set_field/dpsw_get_field`, and a large set of packed structs such as `dpsw_rsp_get_attr`, `dpsw_cmd_vlan_add_if`, `dpsw_cmd_fdb_multicast_op`, `dpsw_cmd_acl_entry`.
- Dependencies: `dpsw.h` for limits like `DPSW_MAX_IF`, `DPSW_MAX_DPBP`; kernel bit macros like `GENMASK`.
- Integration role: defines the binary contract used by `dpsw.c`; fields smaller than a byte are encoded through shift/size macros instead of C bitfields.
- Risks: duplicated macro names like `DPSW_COMPONENT_TYPE_SHIFT/SIZE` appear twice; harmless if identical, but a maintenance smell. Many commands use bitmaps or reversed MAC byte order, so ABI mistakes can be subtle.
- Study notes: follow the packed structs by feature area: IRQ, interface config, VLAN, FDB, control interface, ACL, reflection.
