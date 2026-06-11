# Research: sources/bpf-next/net/ipv4/fou_nl.c

Source group: `group-004064-650bb1264e15`
Grouped report: `Docs/researches/groups/group-004064-650bb1264e15_research.md`

## `sources/bpf-next/net/ipv4/fou_nl.c`
- Purpose: auto-generated generic-netlink policy and operation table for the FOU family.
- Important symbols: `fou_nl_policy[]` validates attributes like `FOU_ATTR_PORT`, `FOU_ATTR_AF`, `FOU_ATTR_IPPROTO`, peer/local addresses, and ifindex; `fou_nl_ops[]` maps `FOU_CMD_ADD/DEL/GET` to `fou_nl_*` handlers.
- Dependencies/config: generated from `Documentation/netlink/specs/fou.yaml`; uses standard netlink/generic-netlink policy macros including exact-length IPv6 validation.
- Integration role: consumed by `fou_core.c` through `fou_nl_family.small_ops` and `policy`.
- Risks/study notes: marked “do not edit directly”; validation flags intentionally disable strict/dump validation, so most semantic checks are deferred to `parse_nl_config()` in `fou_core.c`.
