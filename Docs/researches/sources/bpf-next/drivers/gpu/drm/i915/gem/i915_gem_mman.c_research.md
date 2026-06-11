# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_mman.c

Source group: `group-001672-48e7b9760ab2`
Grouped report: `Docs/researches/groups/group-001672-48e7b9760ab2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_mman.c`
- Purpose: implements GEM mmap ABI and page-fault handling for CPU/WC/GTT mappings, plus fake mmap-offset allocation and revocation.
- Important symbols: `i915_gem_mmap_ioctl()` is the legacy direct-mmap ioctl; `i915_gem_mmap_offset_ioctl()` allocates fake offsets for modern mmap; `vm_fault_cpu()` remaps page-backed or iomem-backed storage directly; `vm_fault_gtt()` pins/binds GGTT VMA, may use partial views, fences, and userfault tracking; `mmap_offset_attach()` manages per-object `i915_mmap_offset`; `i915_gem_mmap()` resolves VMA nodes to objects/MMO entries.
- Dependencies/configuration: depends on anon inode plumbing, DRM VMA offset manager, runtime PM wakerefs, GGTT/vma APIs, PAT availability, reset locking, user extensions, and optional selftests.
- Integration role: this is the CPU-visible memory bridge for GEM objects. It connects ioctl-prepared offsets to fault handlers, enforces cacheability/mapping type policy, revokes stale mappings on GGTT changes, and supports framebuffer mmap and debug access via `vm_access`.
- Risks/study notes: GTT mmap has many caveats documented in the version comment: snoopable objects, fence pressure, revoke-on-suspend, partial mappings. `vm_fault_gtt()` mixes object locking, RPM, reset exclusion, GGTT eviction, and userfault bookkeeping, so lifetime/revocation rules are a key study topic.
