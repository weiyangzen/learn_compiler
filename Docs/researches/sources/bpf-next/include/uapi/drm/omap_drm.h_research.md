# Research: sources/bpf-next/include/uapi/drm/omap_drm.h

Source group: `group-003863-f7347afbcaeb`
Grouped report: `Docs/researches/groups/group-003863-f7347afbcaeb_research.md`

## `sources/bpf-next/include/uapi/drm/omap_drm.h`
- Purpose: OMAP DRM ABI for chipset query/setparam, GEM allocation, deprecated CPU prep/fini, and GEM mmap-info retrieval, including tiled buffer support for the TILER unit.
- Important symbols/configuration: `drm_omap_param` uses `OMAP_PARAM_CHIPSET_ID`; BO creation uses `drm_omap_gem_new` with scanout, cache mode (`CACHED/WC/UNCACHED`), and tile mode (`TILED_8/16/32`) flags; tiled allocation sizes are described through `union omap_gem_size`.
- Dependencies: includes `drm.h`; uses standard DRM ioctl numbering and GEM handle conventions.
- Integration role: userspace allocates linear or tiled buffers consumable by DSS/display hardware, optionally manages coarse CPU cache prep/fini, and asks `drm_omap_gem_info` for the mmap offset plus virtual size needed for mapping.
- Risks: CPU prep/fini ioctls are explicitly deprecated; tiled buffers have a distinction between virtual mmap size and physical backing size; flag combinations encode format/container assumptions that userspace must honor.
- Study notes: this is an older, focused GEM/display-oriented ABI. The most nontrivial detail is the TILER-aware size/flag model and the note that tiled mmap size differs from physical object size.
