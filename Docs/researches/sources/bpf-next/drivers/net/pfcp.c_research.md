# Research: sources/bpf-next/drivers/net/pfcp.c

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/pfcp.c`
**Purpose:** rtnl-link PFCP tunnel netdevice that binds UDP port `PFCP_PORT`, parses PFCP node/session headers, stores metadata in tunnel dst options, and injects traffic via `gro_cells`. **Important symbols/config:** `pfcp_encap_recv()` distinguishes session vs node messages via `PFCP_SEID_FLAG`, fills `struct pfcp_metadata`, pulls the PFCP header, and attaches `IP_TUNNEL_PFCP_OPT_BIT`; `pfcp_link_ops` implements `kind = "pfcp"`; per-net bookkeeping lives in `struct pfcp_net` with `register_pernet_subsys()`. **Dependencies/integration:** uses `udp_tunnel`, `metadata_dst`, `ip_tunnel` helpers, rtnl link creation, and generic netdevice lifecycle. **Risks/study notes:** only IPv4 UDP socket creation is visible here; encapsulation type is set as raw `1` rather than a named PFCP-specific constant; receive path drops on any metadata allocation/pull failure and does not expose richer validation beyond header-length and SEID-flag handling.
