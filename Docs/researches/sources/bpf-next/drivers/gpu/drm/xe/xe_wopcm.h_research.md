# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_wopcm.h

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_wopcm.h`
- Purpose: exports the WOPCM init/size API.
- Important symbols: `xe_wopcm_init()` and `xe_wopcm_size()`.
- Dependencies: includes `xe_wopcm_types.h` for `struct xe_wopcm`.
- Integration role: lets other XE subsystems initialize WOPCM and query nominal platform size.
- Risks: thin API only; behavioral complexity is entirely in the `.c` file.
- Study notes: `xe_wopcm_size()` is part of the public local interface because size policy is platform-specific.
