# Research: sources/bpf-next/net/l2tp/Makefile

Source group: `group-004085-cf650e8e476a`
Grouped report: `Docs/researches/groups/group-004085-cf650e8e476a_research.md`

## `sources/bpf-next/net/l2tp/Makefile`
- Purpose: Kbuild wiring for L2TP objects and their module/built-in behavior.
- Important configuration logic: `obj-$(CONFIG_L2TP) += l2tp_core.o`; `CFLAGS_l2tp_core.o += -I$(src)` exposes local headers; the `$(subst y,$(CONFIG_L2TP),...)` pattern forces satellites like `l2tp_ppp.o`, `l2tp_ip.o`, `l2tp_netlink.o`, `l2tp_eth.o`, and `l2tp_debugfs.o` to follow `L2TP`’s built-in/module mode.
- Dependencies: `l2tp_ip6.o` is built only when both `CONFIG_IPV6` is non-empty and `CONFIG_L2TP_IP` follows `CONFIG_L2TP`.
- Integration role: this file explains why `l2tp_netlink.o` is tied to `CONFIG_L2TP_V3`, and why transport/pseudowire modules load beside `l2tp_core`.
- Risks: the `subst` trick is easy to miss; it changes module linkage semantics and matters for symbol availability and init ordering.
- Study notes: when mapping config to binaries, read this alongside `Kconfig`, not in isolation.
