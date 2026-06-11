# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/crc.h

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/crc.h`
- Purpose: CRC public interface and data model, compiled out entirely when `CONFIG_DEBUG_FS` is disabled.
- Key details: defines user-visible CRC sources, hardware source types, notifier context objects, backend vtable `nv50_crc_func`, and runtime state `nv50_crc`. Integration role: shared contract between head atomic code, core backends, and per-generation CRC implementations. Study note: the `#else` side replaces the API with no-op stubs, so callers can stay unconditional.
