# Research: sources/bpf-next/drivers/misc/sgi-xp/Makefile

Source group: `group-002310-8fc78738bdc5`
Grouped report: `Docs/researches/groups/group-002310-8fc78738bdc5_research.md`

## `sources/bpf-next/drivers/misc/sgi-xp/Makefile`
- Purpose: build manifest for SGI XP/XPC drivers.
- Important symbols/config: `obj-$(CONFIG_SGI_XP)` builds `xp.o`, `xpc.o`, and `xpnet.o`; `xp-y` uses `xp_main.o xp_uv.o`; `xpc-y` uses `xpc_main.o xpc_channel.o xpc_partition.o xpc_uv.o`.
- Dependencies: gated entirely by `CONFIG_SGI_XP`.
- Integration role: shows XP as a base layer and XPC as a higher-level communication module, with UV-specific implementations compiled into each.
- Risks: `xpnet.o` is declared but not shown in this subset, so the visible code is not the full SGI XP feature set.
- Study notes: useful for understanding which files are linked together and which architecture split points exist.
