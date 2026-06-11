# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_vga.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_vga.c`
Purpose: integrates nouveau with Linux VGA arbitration and `vga_switcheroo` power switching. Important symbols: `nouveau_vga_set_decode`, switcheroo callbacks, `nouveau_vga_init/fini`. Dependencies/integration: uses PCI-only device detection, runtime PM hooks, DSM/Optimus helpers, and hotplug reprobe via DRM client events. Risks/study notes: `open_count` check is explicitly racy; code intentionally avoids stricter locking to prevent inversions.
