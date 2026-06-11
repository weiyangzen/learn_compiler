# Research: sources/bpf-next/net/netlink/Makefile

Source group: `group-004117-5f127be64d0f`
Grouped report: `Docs/researches/groups/group-004117-5f127be64d0f_research.md`

## `sources/bpf-next/net/netlink/Makefile`
- Purpose: build rules for the core netlink subsystem objects in this directory.
- Important symbols/configuration: unconditional `obj-y := af_netlink.o genetlink.o policy.o`; conditional `obj-$(CONFIG_NETLINK_DIAG) += netlink_diag.o` with `netlink_diag-y := diag.o`.
- Dependencies: `CONFIG_NETLINK_DIAG` from `Kconfig`.
- Integration role: ensures Generic Netlink support is always built here, which NetLabel’s Generic Netlink families depend on.
- Risks: none in the shown fragment; it is straightforward build wiring.
- Study notes: the Makefile confirms `genetlink.o` is core, not optional, for this tree subset.
