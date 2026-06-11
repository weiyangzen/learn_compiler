# Research: sources/bpf-next/drivers/video/fbdev/geode/Makefile

Source group: `group-003484-865bbd12fc7b`
Grouped report: `Docs/researches/groups/group-003484-865bbd12fc7b_research.md`

## `sources/bpf-next/drivers/video/fbdev/geode/Makefile`
Maps Kconfig selections to module/object composition. `gx1fb`, `gxfb`, and `lxfb` are split into core/display/video (and suspend for GX) object groups, which shows the codebase’s separation between framebuffer core logic and chip-specific display/video backends. No runtime logic here; the main study value is understanding how the Geode sources are linked.
