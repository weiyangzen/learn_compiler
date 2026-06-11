# Research: sources/bpf-next/net/psp/psp-nl-gen.h

Source group: `group-004122-11dc7a67c733`
Grouped report: `Docs/researches/groups/group-004122-11dc7a67c733_research.md`

## `sources/bpf-next/net/psp/psp-nl-gen.h`
Purpose: generated declarations shared between PSP generic-netlink boilerplate and hand-written PSP code.

Important symbols/configuration:
- Exports `psp_keys_nl_policy`, `psp_nl_family`, multicast group enum, and prototypes for lock helpers plus command handlers.

Dependencies:
- Includes generic netlink and PSP UAPI definitions.

Integration role:
- Interface boundary between generated command table/policies and manual implementations.

Risks:
- Like the `.c` peer, it should be treated as generated ABI glue.

Study notes:
- Compact index of required handler entrypoints.
