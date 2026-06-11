# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_mmap.c

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_mmap.c`
Purpose: helper to mmap i915 GEM vma-offset nodes inside selftests.

Important symbols/configuration: `igt_mmap_offset_with_file()` looks up exact vma-offset nodes, temporarily grants access with `drm_vma_node_allow`, performs `vm_mmap`, then revokes; `igt_mmap_offset()` obtains a mock DRM file first.

Dependencies/integration: relies on DRM VMA offset manager APIs, mock file creation, and `vm_mmap`.

Risks: assumes exact lookup by page-based offset/size; temporary access grant must always be revoked.

Study notes: useful when tests need to exercise userspace-style mmap without real userspace.
