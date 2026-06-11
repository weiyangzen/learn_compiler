# Research: sources/bpf-next/include/uapi/linux/batman_adv.h

Source group: `group-003866-f1fca787f443`
Grouped report: `Docs/researches/groups/group-003866-f1fca787f443_research.md`

## `sources/bpf-next/include/uapi/linux/batman_adv.h`
Purpose: Netlink/rtnetlink UAPI for batman-adv control and status querying: multicast groups, translation-table flags, gateway modes, netlink attributes, commands, TP meter stop reasons, and link-layer nested attributes.

Important symbols/configuration: `BATADV_NL_NAME`, multicast groups `BATADV_NL_MCAST_GROUP_CONFIG`/`TPMETER`, enums `batadv_tt_client_flags`, `batadv_mcast_flags_priv`, `batadv_gw_modes`, large attribute enum `batadv_nl_attrs`, command enum `batadv_nl_commands`, TP meter reason enum, and `batadv_ifla_attrs`.

Dependencies/integration: Pure constant header with no struct layouts. It provides the symbolic IDs used by generic netlink and rtnetlink clients to query mesh interfaces, hard interfaces, translation tables, originators, gateways, and configuration knobs.

Risks: Attribute and command numbering are ABI. The “add above here, update the policy” comments imply tight coupling to kernel-side netlink policy tables not shown here. Some flags mix public and private semantics; consumers should not assume private multicast flags are stable beyond this explicit UAPI.

Study notes: Read this as the control-plane companion to `batadv_packet.h`: this file names netlink-facing metadata, while `batadv_packet.h` defines mesh wire packets.
