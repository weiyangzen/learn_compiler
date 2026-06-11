# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_sprite_uapi.h

Source group: `group-001668-e1934a77644c`
Grouped report: `Docs/researches/groups/group-001668-e1934a77644c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_sprite_uapi.h`
- Purpose: tiny header exporting the sprite colorkey ioctl implementation.
- Important symbols: `intel_sprite_set_colorkey_ioctl()`.
- Dependencies: only forward declarations for `drm_device` and `drm_file`.
- Integration role: lets ioctl dispatch code call into the sprite-UAPI implementation without pulling in private internals.
- Risks: none in the header itself beyond the fact that it exposes a legacy UAPI entrypoint whose semantics are platform-conditional in the `.c` file.
- Study notes: pair with `intel_sprite_uapi.c`; there is no other API surface here.
