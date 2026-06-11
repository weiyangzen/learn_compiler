# Research: sources/bpf-next/fs/lockd/netlink.h

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/lockd/netlink.h`
- Purpose: generated internal header for lockd’s Generic Netlink integration.
- Important symbols: declarations for `lockd_nl_server_set_doit()`, `lockd_nl_server_get_doit()`, and `lockd_nl_family`.
- Dependencies/configuration: generated from the same netlink YAML spec as `netlink.c`; includes both generic netlink headers and the UAPI lockd netlink header.
- Integration role: thin declaration bridge between generated family boilerplate and hand-written handler implementations elsewhere.
- Risks: same regeneration caveat as `netlink.c`; symbol signatures are part of the internal contract used by family registration.
- Study notes: little logic here; useful mainly for locating entrypoints.
