# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_gem.h

Source group: `group-001697-ef3c2a5b58fc`
Grouped report: `Docs/researches/groups/group-001697-ef3c2a5b58fc_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_gem.h`
- Purpose: public GEM wrapper declarations, kernel-only BO flag definitions, and conversion helpers between DRM/shmem/PowerVR object types.
- Important symbols/configuration: `PVR_BO_CPU_CACHED`, `PVR_BO_FW_NO_CLEAR_ON_RESET`, `PVR_BO_FW_FLAGS_DEVICE_CACHED/UNCACHED`, `struct pvr_gem_object`, and inline get/put/size/vmap SG-table helpers.
- Dependencies: includes UAPI BO flags, rogue heap/meta headers, DRM GEM/shmem, SG tables, and standard kernel types.
- Integration role: shared by nearly every subsystem that allocates or maps device memory. It encodes the policy distinction between public UAPI bits and driver-private kernel bits.
- Risks: `flags` is treated as immutable after creation, so all caching/protection semantics must be chosen correctly up front; comments mention “shem_gem” typo but intent is clear.
- Study notes: the flag documentation is high value because many later APIs implicitly depend on “FW objects imply `DRM_PVR_BO_PM_FW_PROTECT` and usually WC CPU mappings.”
