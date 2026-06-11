# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.h

Source group: `group-001445-bb4404952fe5`
Grouped report: `Docs/researches/groups/group-001445-bb4404952fe5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.h`
- Purpose: small public header for the DCN 3.5.1 resource pool.
- Important symbols: `struct dcn351_resource_pool` is just a `resource_pool` wrapper; `TO_DCN351_RES_POOL` is the cast helper; `dcn351_create_resource_pool()` is the exported constructor.
- Configuration/data exposure: declares external DML bounding-box symbols `dcn3_51_ip` and `dcn3_51_soc`, which are the expected ASIC-specific performance-model inputs for this generation.
- Dependencies: depends only on `core_types.h` here, but semantically couples callers to the generic DC core resource model.
- Integration role: this header is the handoff point used by higher-level init code to instantiate DCN351 resources without knowing the internal constructor layout.
- Risks/study notes: the header advertises `dcn3_51_*`, but the `.c` file shown still initializes legacy DML with `dcn3_5_*`; that mismatch is useful to track when studying how fully DCN351 diverges from DCN35.
