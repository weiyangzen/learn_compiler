# Research: sources/bpf-next/drivers/net/dsa/vitesse-vsc73xx-platform.c

Source group: `group-002377-e4315d631945`
Grouped report: `Docs/researches/groups/group-002377-e4315d631945_research.md`

## `sources/bpf-next/drivers/net/dsa/vitesse-vsc73xx-platform.c`
- Purpose: platform/MMIO transport for VSC73xx. It maps a memory resource, translates `(block, subblock, reg)` into device offsets, performs big-endian register I/O, and delegates lifecycle to the shared core.
- Important symbols: `struct vsc73xx_platform`, `vsc73xx_make_addr()`, `vsc73xx_platform_read/write()`, probe/remove/shutdown hooks, and OF match table for supported chips.
- Dependencies/integration: uses `devm_platform_ioremap_resource`, `ioread32be`/`iowrite32be`, and calls `vsc73xx_probe/remove/shutdown`.
- Risks: all address validation is coarse (`vsc73xx_is_addr_valid`); transport code itself has no retry or fault recovery beyond probe failure.
- Study notes: useful as the cleanest example of the VSC73xx bus abstraction: just populate `vsc73xx.ops` and hand off to core.
