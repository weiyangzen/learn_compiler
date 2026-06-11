# Research: sources/bpf-next/drivers/gpu/drm/drm_displayid_internal.h

Source group: `group-001628-42c8d2416996`
Grouped report: `Docs/researches/groups/group-001628-42c8d2416996_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_displayid_internal.h`
- Purpose: private type/constant definitions for DisplayID parsing.
- Important symbols/configuration: block/tag constants for DisplayID 1.x and 2.0, product-type/primary-use constants, packed structs for headers and selected block payloads (`displayid_header`, `displayid_block`, tiled/detailed/formula/vendor-specific blocks), and the private `displayid_iter` state structure plus iteration API declarations.
- Dependencies: Linux `types.h`/`bits.h`, forward declaration of `struct drm_edid`.
- Integration role: shared schema for `drm_displayid.c` and any internal DRM parser code that needs raw DisplayID layouts and iteration state.
- Risks: these packed structure definitions are effectively binary parsing ABI inside the core; mistakes in sizes or field ordering would corrupt interpretation of on-wire EDID/DisplayID data.
- Study notes: the header is mostly a parsing vocabulary. The most practically important pieces are the tag constants and `displayid_iter`, which explain what the iterator in `drm_displayid.c` preserves across sections.
