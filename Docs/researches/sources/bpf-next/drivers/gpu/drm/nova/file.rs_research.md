# Research: sources/bpf-next/drivers/gpu/drm/nova/file.rs

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nova/file.rs`
- Purpose: DRM file hooks and Nova ioctl implementations.
- Important symbols/deps: `File::get_param()`, `gem_create()`, `gem_info()`, and `DriverFile::open()`.
- Integration/risk/study notes: current ABI is tiny: query VRAM BAR size from PCI BAR1, create page-aligned GEM objects, and query GEM size. Unsupported params return `EINVAL`; no authentication or memory placement policy beyond GEM object allocation is visible here.
