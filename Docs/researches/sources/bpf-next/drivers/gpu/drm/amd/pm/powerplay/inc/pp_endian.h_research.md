# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/pp_endian.h

Source group: `group-001592-4277573ad9c5`
Grouped report: `Docs/researches/groups/group-001592-4277573ad9c5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/pp_endian.h`
- Purpose: endian-conversion wrappers for SMC/host data exchange.
- Important symbols: `PP_HOST_TO_SMC_UL/US`, `PP_SMC_TO_HOST_UL/US`, and in-place conversion macros.
- Dependencies: expects kernel byteorder helpers like `cpu_to_be32`, `be32_to_cpu`, `cpu_to_be16`, `be16_to_cpu` to be available via upstream includes.
- Integration role: documents that SMC-facing fields use big-endian encoding for 16/32-bit values and centralizes the conversion idiom.
- Risks: only 16-bit and 32-bit helpers are provided; callers must not assume 64-bit coverage. The in-place macros evaluate lvalues once but still rely on correct type width.
