# Research: sources/bpf-next/drivers/video/fbdev/Makefile

Source group: `group-003477-08a84b3bdfd6`
Grouped report: `Docs/researches/groups/group-003477-08a84b3bdfd6_research.md`

## `sources/bpf-next/drivers/video/fbdev/Makefile`
Purpose: maps `CONFIG_FB_*` selections to the actual fbdev objects and subdirectories compiled into the kernel.

Important symbols/configuration:
- `obj-y += core/` makes common fbdev core code unconditional within this directory.
- Helper objects are conditionally added for shared logic: `macmodes.o`, `sbuslib.o`, `wmt_ge_rops.o`.
- Hardware drivers are mostly one-object mappings such as `CONFIG_FB_ACORN -> acornfb.o`, `CONFIG_FB_ARC -> arcfb.o`, `CONFIG_FB_ASILIANT -> asiliantfb.o`.
- Some configs pull in subdirectories rather than a single TU: `matrox/`, `riva/`, `nvidia/`, `aty/`, `sis/`, `via/`, `kyro/`, `savage/`, `geode/`, `mb862xx/`, `omap/`, `omap2/`, `mmp/`.

Dependencies:
- Entirely driven by Kconfig symbol names; no local conditionals beyond `obj-$(CONFIG_...)`.
- A few entries intentionally duplicate helper objects when needed, e.g. `CONFIG_FB_ATY += aty/ macmodes.o`.

Integration role:
- It is the concrete build manifest for the fbdev tree. Kconfig decides whether a symbol exists; this file decides which source files are linked for that symbol.
- Ordering is meaningful in comments: hardware-specific drivers first, then platform/fallback drivers, then `vfb` last as a testing-only device.

Risks:
- Shared subdirectory/object reuse means symbol ownership is not one-to-one; e.g. `aty/` services multiple configs.
- Unconditional `obj-y += omap/` and `omap2/` means those directories must internally self-gate their contents correctly.

Study notes:
- This file is the quickest way to trace from a config symbol to an implementation file.
- Comparing this with Kconfig exposes which features are pure helpers versus user-visible drivers.
