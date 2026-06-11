# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/push206e.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/push206e.h`
Thin extension over `push006c.h` for class `NV206E`. It adds `PUSH_CALL()` encoding a CALL opcode via `NV206E` DMA fields, so callers can emit nested pushbuffer control flow. Dependency surface is minimal (`cl206e.h`); correctness hinges on offset masking and matching hardware packet semantics.
