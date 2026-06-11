# Research: sources/bpf-next/net/ieee802154/Makefile

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/ieee802154/Makefile`
Build composition for the IEEE 802.15.4 stack: core, legacy netlink, nl802154, header ops, sysfs, PAN management, tracing, plus socket and always-built `6lowpan/`. It is a compact map of subsystem boundaries and trace-specific CFLAGS. Study note: useful for locating where control plane (`netlink.c`, `nl-*.c`, `nl802154.c`) and dataplane (`header_ops.c`, `pan.c`, 6lowpan) split.
