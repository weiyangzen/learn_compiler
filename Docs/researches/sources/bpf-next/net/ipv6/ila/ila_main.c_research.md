# Research: sources/bpf-next/net/ipv6/ila/ila_main.c

Source group: `group-004077-40f13aaa4f7d`
Grouped report: `Docs/researches/groups/group-004077-40f13aaa4f7d_research.md`

## `sources/bpf-next/net/ipv6/ila/ila_main.c`
- Purpose: top-level ILA module initialization, per-net lifecycle, and generic netlink family registration.
- Important symbols: `ila_nl_family` defines the userspace API surface; `ila_nl_ops[]` maps add/del/flush/get commands to translation-table handlers; per-net hooks `ila_init_net()`, `ila_pre_exit_net()`, `ila_exit_net()` delegate to xlat code; module init registers per-net state, netlink family, and lwtunnel ops.
- Dependencies: generic netlink, per-net generic storage, the translation subsystem (`ila_xlat_*`, not shown here), and `ila_lwt_*`.
- Integration role: control-plane entry point for the ILA subsystem and the owner of module-wide registration ordering.
- Risks: visible functionality is incomplete without `ila_xlat.c`; shutdown order matters because per-net translation teardown, netlink family removal, and lwtunnel unregister must remain consistent.
- Study notes: this file is mostly orchestration. The real data path lives in `ila_common.c`/`ila_lwt.c`, while the missing `ila_xlat.c` likely implements the generic-netlink-managed translation table.
