# Research: sources/bpf-next/net/dsa/Makefile

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/dsa/Makefile`
- Purpose: build wiring for DSA core objects, tag drivers, and stubs.
- Important symbols/config: `dsa_core-y`, per-tagger `obj-$(CONFIG_NET_DSA_TAG_*)`, `obj-y := stubs.o` when `CONFIG_NET_DSA` is set, and `CFLAGS_trace.o := -I$(src)`.
- Dependencies/integration: the core aggregates conduit/devlink/netlink/port/switch/tag/user logic into `dsa_core.o`; tag drivers remain separate modules/objects.
- Risks/study notes: `stubs.o` is always built alongside DSA to support built-in callers; trace compilation depends on the local include path override.
