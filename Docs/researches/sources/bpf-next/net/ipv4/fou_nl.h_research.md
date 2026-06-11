# Research: sources/bpf-next/net/ipv4/fou_nl.h

Source group: `group-004064-650bb1264e15`
Grouped report: `Docs/researches/groups/group-004064-650bb1264e15_research.md`

## `sources/bpf-next/net/ipv4/fou_nl.h`
- Purpose: auto-generated internal header for the FOU generic-netlink interface.
- Important symbols: exports `fou_nl_policy`, `fou_nl_ops`, and the `fou_nl_add_doit()`, `fou_nl_del_doit()`, `fou_nl_get_doit()`, `fou_nl_get_dumpit()` prototypes.
- Dependencies/config: tied to `uapi/linux/fou.h` and generic-netlink headers; regeneration is driven by the same YNL source spec as `fou_nl.c`.
- Integration role: compile-time contract between generated netlink definitions and `fou_core.c`.
- Risks/study notes: small file, but it is the authoritative declaration point for the generated control-plane ABI wiring inside the kernel tree.
