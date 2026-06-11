# Research: sources/bpf-next/drivers/gpu/Makefile

Source group: `group-001317-93165e496d8c`
Grouped report: `Docs/researches/groups/group-001317-93165e496d8c_research.md`

## `sources/bpf-next/drivers/gpu/Makefile`
Top-level GPU build orchestration: `buddy.o` is linked before other GPU code, then core subdirs (`host1x/ drm/ vga/ tests/`) and optional trees are added by config. The comments make link order a real integration requirement, especially for `host1x`/`drm/tegra` and for `buddy.o` because other drivers use it. Risk is build-order sensitivity rather than runtime logic. Study note: this file explains why the generic allocator lives at `drivers/gpu/buddy.c` instead of under DRM.
