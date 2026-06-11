# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_jpeg.h

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_jpeg.h`
Declares JPEG constants, register-access macros for DPG/SRAM programming, per-instance/ring state, RAS wrapper structs, and the top-level `amdgpu_jpeg` state. It also exports helpers for lifecycle, tests, RAS, power-management helpers, dumps, and CS parsing.

Important configuration includes maximum instances/rings, allowed register ranges, harvest bits, and the `caps`/`supported_reset` fields that feed userspace and debug interfaces. Study note: many macros directly assume an `adev` variable in scope, so they are convenience macros for backend C files rather than general-purpose helpers.
