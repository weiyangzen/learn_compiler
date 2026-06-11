# Research: sources/bpf-next/net/shaper/shaper_nl_gen.h

Source group: `group-004139-6f9252bd517f`
Grouped report: `Docs/researches/groups/group-004139-6f9252bd517f_research.md`

## `sources/bpf-next/net/shaper/shaper_nl_gen.h`
Purpose: generated header declaring net shaper netlink policies, hook functions, and the generic-netlink family object.

Important symbols/configuration: extern declarations for the nested policies, pre/post doit/dumpit hooks, command handlers, and `extern struct genl_family net_shaper_nl_family`.

Dependencies: shared by `shaper.c` and generated code; includes netlink/genetlink and `uapi/linux/net_shaper.h`.

Integration role: the interface boundary between generated registration code and handwritten implementation.

Risks: must stay synchronized with the generated `.c` and the YAML spec; otherwise prototypes or attribute enum bounds can drift.

Study notes: mostly a map of which handlers exist; logic is elsewhere.
