# Research: sources/bpf-next/net/l2tp/Kconfig

Source group: `group-004085-cf650e8e476a`
Grouped report: `Docs/researches/groups/group-004085-cf650e8e476a_research.md`

## `sources/bpf-next/net/l2tp/Kconfig`
- Purpose: build-time feature matrix for the L2TP subsystem and its optional components.
- Important configuration: `L2TP` is the root tristate and selects `NET_UDP_TUNNEL`; `L2TP_V3` enables v3-only features; `L2TP_IP` adds plain-IP encapsulation sockets; `L2TP_ETH` adds Ethernet pseudowires; `L2TP_DEBUGFS` adds runtime debug visibility gated by `DEBUG_FS`.
- Dependencies: `L2TP` depends on `INET`; `L2TP_IP` and `L2TP_ETH` both depend on `L2TP_V3`; `L2TP_DEBUGFS` depends on both `L2TP` and `DEBUG_FS`.
- Integration role: these symbols drive which objects in `net/l2tp/Makefile` are built and therefore which transport/pseudowire management surfaces exist in the kernel image.
- Risks: several features are modular and optional, so runtime behavior depends on module availability; v3-only options are easy to misread if studying only the dataplane code.
- Study notes: use this file first to bound which codepaths matter for a given kernel config, especially `L2TP_IP`, `L2TP_ETH`, and `L2TP_DEBUGFS`.
