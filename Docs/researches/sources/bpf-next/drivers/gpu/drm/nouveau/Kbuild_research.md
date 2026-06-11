# Research: sources/bpf-next/drivers/gpu/drm/nouveau/Kbuild

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/Kbuild`
- Purpose: Build composition file for the Nouveau DRM driver stack.
- Important symbols/config: Adds include paths for `include`, `nvkm`, and GSP subtrees; composes `nouveau-y` from `nvif/Kbuild`, `nvkm/Kbuild`, core DRM objects, memory-management objects, modesetting pieces, command submission, and family-specific fence code; conditionally adds ACPI, debugfs, platform, LED, SVM/DMEM, and backlight support.
- Dependencies/integration: Includes `dispnv04/Kbuild` and `dispnv50/Kbuild`, so this file is the top-level route by which the NV04 display subset under study enters the final module.
- Risks/study notes: Ordering matters because `nouveau-y` is incrementally built; config guards mirror `Kconfig` and can materially change available subsystems.
