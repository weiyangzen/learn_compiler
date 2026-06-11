# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/msgfn.h

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/msgfn.h`
- Purpose: enumerates asynchronous GSP event message IDs.
- Important symbols/config: `NV_VGPU_MSG_EVENT_*` values from `FIRST_EVENT` through `NUM_EVENTS`.
- Dependencies: `nvrm/nvtypes.h`; macro form allows inclusion into larger enum-generation flows.
- Integration role: event IDs are consumed by notification registration and dispatch code; `gsp.c` explicitly registers `GSP_POST_NOCAT_RECORD` and `GSP_LOCKDOWN_NOTICE`.
- Risks: macro-generated enums rely on include-order conventions (`E` macro override); adding/removing values changes the public event ABI.
- Study notes: the header is not just logging-related; it defines the firmware-to-host interrupt/message namespace.
