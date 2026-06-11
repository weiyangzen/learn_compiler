# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_device_info.h

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_device_info.h`
Declares the feature/quirk/enhancement storage layouts and setters. It also defines a small public enum of derived UAPI feature queries and META core identifiers. Integration role is the authoritative host-side schema for firmware-discovered capabilities. Study note: many feature fields are paired `has_*` booleans plus `u64` values, which matches the parsing logic in `pvr_device_info.c`.
