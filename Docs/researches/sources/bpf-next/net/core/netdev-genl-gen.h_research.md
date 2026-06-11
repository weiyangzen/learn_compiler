# Research: sources/bpf-next/net/core/netdev-genl-gen.h

Source group: `group-004049-efe89965231c`
Grouped report: `Docs/researches/groups/group-004049-efe89965231c_research.md`

## `sources/bpf-next/net/core/netdev-genl-gen.h`
- Purpose: generated header declaring the `netdev` generic-netlink family, shared policies, and handler prototypes.
- Important symbols/config:
  - Extern declarations for nested policies used by generated/handwritten code.
  - Prototypes for all `netdev_nl_*` do/dump handlers.
  - Multicast-group enum and exported `netdev_nl_family`.
  - Socket private init/destroy hook declarations.
- Dependencies: generic netlink headers, UAPI `linux/netdev.h`, and `netdev_netlink.h`.
- Integration role: compile-time contract between generated family wiring and the actual handler implementation units.
- Risks:
  - Like the `.c` twin, this is regeneration-owned surface; divergence from the YAML spec would produce compile or ABI drift.
- Study notes:
  - Useful mainly as an index of supported commands and the handler names that implement them.
