# Research: sources/bpf-next/include/drm/intel/display_parent_interface.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/intel/display_parent_interface.h`
This is the main internal vtable contract from the parent Intel GPU driver to the display subdriver, grouping many service families (`bo`, `dpt`, `dsb`, `frontbuffer`, `hdcp`, `rpm`, `stolen`, etc.) plus a few generic callbacks. It depends mostly on forward declarations and DRM/core kernel types, and integrates as the service surface passed into display probe/init; key risk is version skew and partial initialization, since most pointers are mandatory and only explicitly marked callbacks are optional/NULL-checked.
