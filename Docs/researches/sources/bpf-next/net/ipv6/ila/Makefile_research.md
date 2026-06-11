# Research: sources/bpf-next/net/ipv6/ila/Makefile

Source group: `group-004077-40f13aaa4f7d`
Grouped report: `Docs/researches/groups/group-004077-40f13aaa4f7d_research.md`

## `sources/bpf-next/net/ipv6/ila/Makefile`
- Purpose: Kbuild manifest for the IPv6 ILA module.
- Important symbols/configuration: `obj-$(CONFIG_IPV6_ILA) += ila.o` gates the module on `CONFIG_IPV6_ILA`; `ila-objs := ila_main.o ila_common.o ila_lwt.o ila_xlat.o` defines the composite object list.
- Dependencies: Kbuild only; actual implementation depends on the listed object files.
- Integration role: ties the ILA subsystem into kernel build selection and defines its object composition.
- Risks: build-only file; the visible risk is that understanding the module is incomplete here because `ila_xlat.o` is referenced but not present in the prompt.
- Study notes: use this as the top-level map for the `ila/` subtree: generic netlink + per-net setup in `ila_main.c`, checksum/address rewrite logic in `ila_common.c`, and lwtunnel integration in `ila_lwt.c`.
