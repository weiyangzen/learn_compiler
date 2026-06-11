# Research: sources/bpf-next/include/uapi/linux/ip_vs.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/ip_vs.h`
Purpose: public control ABI for IPVS load balancing, covering legacy socket options and generic netlink attributes. Important symbols: service/destination/connection flags, `IP_VS_SO_SET_*` and `IP_VS_SO_GET_*`, user structs like `ip_vs_service_user`, `ip_vs_dest_user`, stats structs, and netlink enums `IPVS_CMD_*`, `IPVS_SVC_ATTR_*`, `IPVS_DEST_ATTR_*`. Dependencies/integration: depends only on UAPI integer types; bridges old setsockopt-based control and newer generic-netlink management. Risks/study notes: multiple parallel ABIs exist in one header; some fields are IPv4-specific (`__be32 addr`) while netlink attrs add more extensibility, so trace which interface a userspace tool actually uses.
