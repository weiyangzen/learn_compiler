# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_vlan.c

Source group: `group-002595-b9e3cf936e62`
Grouped report: `Docs/researches/groups/group-002595-b9e3cf936e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_vlan.c`
- Purpose: VLAN membership, PVID/native VLAN handling, PGID mask programming, and forwarding-mask application for Sparx5 ports.
- Important symbols: `sparx5_vlan_init()`, `sparx5_vlan_port_setup()`, `sparx5_vlan_vid_add()`, `sparx5_vlan_vid_del()`, `sparx5_vlan_port_apply()`, `sparx5_pgid_*()`, `sparx5_update_fwd()`.
- Dependencies: Sparx5 register definitions and driver core state from `sparx5_main_regs.h` / `sparx5_main.h`; Linux bitmap helpers.
- Integration role: not VCAP code directly, but it programs VLAN and forwarding state that VCAP keys/actions classify against, especially VID/tagging-related keys and egress behavior.
- Risks and study notes: VID 0 deletion is intentionally ignored to preserve untagged reception semantics; a port can only have one “native” untagged egress VLAN via `port->vid`; register updates span up to three 32-bit words and only write extra words when `is_sparx5()` is true.
