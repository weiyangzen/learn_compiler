# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_mmio_gem.c

Source group: `group-001840-0e26f3e08653`
Grouped report: `Docs/researches/groups/group-001840-0e26f3e08653_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_mmio_gem.c`
- Purpose: exposes selected MMIO physical regions to userspace through a synthetic GEM object with an mmap offset.
- Important symbols/configuration: `struct xe_mmio_gem` stores `phys_addr`; `xe_mmio_gem_create()` validates page alignment, initializes a private GEM object, allocates an mmap fake offset, and grants VMA access to a DRM file; mmap is deferred to `xe_mmio_gem_vm_fault()`, which inserts PFNs for the full VMA, or a shared zero page via `xe_mmio_gem_vm_fault_dummy_page()` if `drm_dev_enter()` fails.
- Dependencies/integration/risks: depends on GEM/VMA-node infrastructure and raw PFN insertion; security is explicitly called out in the doc comment, and correctness relies on exposing only safe page-aligned register ranges and requiring exact-size shared mappings.
