# Research: sources/bpf-next/include/drm/drm_gem_shmem_helper.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_gem_shmem_helper.h`
Defines SHMEM-backed GEM objects (`drm_gem_shmem_object`), their lifecycle, page pin/vmap/madvise/purge helpers, object-function wrappers, import/dumb-create helpers, and a default driver-op macro. Important state includes page arrays, pin/vmap reference counts, `madv`, optional imported `sgt`, and write-combine hint `map_wc`. It depends on GEM, PRIME, file/ioctl helpers, memory-management types, and optional KUnit test helpers. This is the standard backend for many software/simple KMS drivers; main risks are purgeability semantics, pin/vmap count discipline, and the distinction between locked and unlocked helper variants.
