# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_fdinfo.c

Source group: `group-001324-5df64c7cee37`
Grouped report: `Docs/researches/groups/group-001324-5df64c7cee37_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_fdinfo.c`
- Purpose: emits per-file-descriptor GPU memory and engine-usage statistics for `/proc/.../fdinfo`.
- Important symbols/config: `amdgpu_ip_name[]` maps hardware IP enum values to output names such as `gfx`, `compute`, `dma`, `dec`, `enc`, `jpeg`, `vpe`.
- Core logic: `amdgpu_show_fdinfo()` gathers VM memory stats via `amdgpu_vm_get_memory()` and engine busy time via `amdgpu_ctx_mgr_usage()`, then prints standard DRM memory stats, legacy amdgpu aliases, AMD-specific eviction/request counters, and `drm-engine-*` nanosecond usage lines.
- Dependencies: DRM printer helpers, fdinfo support, `amdgpu_vm`, GEM stats, and context manager accounting.
- Integration role: wired into the DRM driver’s `.show_fdinfo` callback in `amdgpu_drv.c`.
- Risks/study notes: output format is effectively userspace ABI; comments explicitly point to `drm-usage-stats.rst`. Name collisions are intentional in the IP array (`UVD` and `VCN_DEC` both map to `dec`, etc.).
