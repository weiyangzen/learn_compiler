# Research: sources/bpf-next/drivers/video/fbdev/geode/Kconfig

Source group: `group-003484-865bbd12fc7b`
Grouped report: `Docs/researches/groups/group-003484-865bbd12fc7b_research.md`

## `sources/bpf-next/drivers/video/fbdev/geode/Kconfig`
Build-time configuration for the AMD Geode fbdev family. `FB_GEODE` is the umbrella boolean gated on fbdev + PCI + x86-family targets, while `FB_GEODE_LX`, `FB_GEODE_GX`, and `FB_GEODE_GX1` each select `FB_IOMEM_HELPERS` and define module names `lxfb`, `gxfb`, and `gx1fb`. Integration role is purely configuration plumbing; study note is that all subdrivers require the parent `FB_GEODE` symbol.
