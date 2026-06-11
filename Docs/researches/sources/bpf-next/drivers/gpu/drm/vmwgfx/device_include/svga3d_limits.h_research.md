# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga3d_limits.h

Source group: `group-001824-4bd9a138e331`
Grouped report: `Docs/researches/groups/group-001824-4bd9a138e331_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga3d_limits.h`
Purpose: central limit constants for the SVGA 3D protocol.

Important symbols/configuration: max context/surface counts, max UAVs/render targets, max shader IDs, texture units/lights, shader memory, clip planes, surface array sizes, vertex arrays, sample count, and sandbox/“SBX” data-size ranges.

Dependencies/integration: included by command/type/register headers to size arrays and validate guest-visible resource bounds.

Risks/study notes: this is effectively part of the ABI. Duplicate constants also appear in other headers, so consistency matters. Some values are policy bounds rather than wire-format necessities, so consumers may rely on them for allocation sizing.
