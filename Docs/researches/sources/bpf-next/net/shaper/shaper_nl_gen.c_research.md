# Research: sources/bpf-next/net/shaper/shaper_nl_gen.c

Source group: `group-004139-6f9252bd517f`
Grouped report: `Docs/researches/groups/group-004139-6f9252bd517f_research.md`

## `sources/bpf-next/net/shaper/shaper_nl_gen.c`
Purpose: auto-generated generic-netlink glue for the net shaper family, including attribute policies and split-op registration.

Important symbols/configuration: `net_shaper_handle_nl_policy`, `net_shaper_leaf_info_nl_policy`, per-command policies for `GET`, `SET`, `DELETE`, `GROUP`, and `CAP_GET`, the `net_shaper_nl_ops[]` table, and the exported `net_shaper_nl_family`.

Dependencies: generated against `Documentation/netlink/specs/net_shaper.yaml`, includes `uapi/linux/net_shaper.h` and the handwritten hook declarations from `shaper_nl_gen.h`.

Integration role: binds user-space netlink commands and attribute validation to the handwritten implementations in `shaper.c`, including separate pre/post handlers for normal, write-locked, and dump paths.

Risks: generated policies enforce only structural/type constraints; semantic validation is deferred to `shaper.c`. `parallel_ops = true` means concurrency assumptions must be handled by the handwritten pre/post locking strategy.

Study notes: useful reference for the exact attribute sets each command accepts and for which commands require admin permission (`SET`, `DELETE`, `GROUP`).
