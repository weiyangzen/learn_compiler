# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_bo.h

Source group: `group-001647-b91224bedd7e`
Grouped report: `Docs/researches/groups/group-001647-b91224bedd7e_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_bo.h`
- Purpose: header for the display-side BO wrapper API.
- Important symbols/configuration: declares query helpers for tiling/userptr/shmem/protection, mmap/page-read utilities, BO description, and framebuffer BO init/fini/lookup helpers.
- Dependencies: forward declarations for GEM, DRM file/framebuffer structs, `seq_file`, `vm_area_struct`, and `intel_display`.
- Integration role: small abstraction boundary so display code can use BO services without importing parent implementation details directly.
- Risks: the header exposes a broad enough API that callers may assume uniform behavior, but optional-vs-required backend hooks are only visible in the `.c` implementation.
- Study notes: paired closely with `intel_bo.c`; no standalone logic here.
