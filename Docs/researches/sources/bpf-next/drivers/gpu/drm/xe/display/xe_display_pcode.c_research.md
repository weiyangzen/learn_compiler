# Research: sources/bpf-next/drivers/gpu/drm/xe/display/xe_display_pcode.c

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_display_pcode.c`
Adapts xe root-tile PCODE helpers to the shared display pcode interface. Key functions are thin wrappers around `xe_pcode_read`, `xe_pcode_write_timeout`, and `xe_pcode_request`, exported via `xe_display_pcode_interface`. Integration role is simple delegation; study note is that all display PCODE traffic is routed to the root tile.
