# Research: sources/bpf-next/net/handshake/genl.c

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/handshake/genl.c`
- Purpose: auto-generated generic-netlink family definition for handshake commands and multicast groups.
- Important symbols: per-command policies `handshake_accept_nl_policy[]`, `handshake_done_nl_policy[]`, `handshake_nl_ops[]`, multicast groups `HANDSHAKE_NLGRP_NONE` / `HANDSHAKE_NLGRP_TLSHD`, and `handshake_nl_family`.
- Dependencies/integration: generated from `Documentation/netlink/specs/handshake.yaml`; handlers are implemented in `netlink.c`.
- Risks/study notes: this is ABI glue, so command IDs, maxattr bounds, and admin-permission flags matter more than algorithmic logic. Manual edits are discouraged by the generator header.
