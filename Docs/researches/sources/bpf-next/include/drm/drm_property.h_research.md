# Research: sources/bpf-next/include/drm/drm_property.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_property.h`
Purpose: core KMS property and blob object model. Important symbols: `drm_property_enum`, `drm_property`, `drm_property_blob`, `drm_prop_enum_list`, `drm_property_type_is()`, property creation helpers for range/enum/bitmask/object/bool/blob, blob replacement helpers, and lookup/get/put APIs. Dependencies: mode objects, UAPI `drm_mode.h`, list handling. Integration role: properties are the metadata/state transport for both legacy and especially atomic KMS; risks are misdeclaring type flags, misunderstanding object-vs-blob semantics, and mishandling blob lifetime. Study notes: the long `@flags` documentation is the key reference for userspace-visible semantics.
