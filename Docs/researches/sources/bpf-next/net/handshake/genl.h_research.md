# Research: sources/bpf-next/net/handshake/genl.h

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/handshake/genl.h`
- Purpose: generated header exporting handshake netlink family declarations and handler prototypes.
- Important symbols: `handshake_nl_accept_doit()`, `handshake_nl_done_doit()`, `handshake_nl_family`, multicast-group enum.
- Dependencies/integration: included by handshake runtime code; tied to the same YAML-generated ABI as `genl.c`.
- Risks/study notes: minimal logic, but central for keeping hand-written code aligned with generated family metadata.
