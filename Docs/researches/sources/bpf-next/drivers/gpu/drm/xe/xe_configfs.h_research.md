# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_configfs.h

Source group: `group-001832-e868ca13ed30`
Grouped report: `Docs/researches/groups/group-001832-e868ca13ed30_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_configfs.h`
- Purpose: public interface for configfs-backed device configuration, with compile-time stubs when `CONFIG_CONFIGFS_FS` is disabled.
- Important symbols/configuration: accessors for survivability mode, GT/engine masks, PSMI, context-restore command streams, and PF SR-IOV settings; stub defaults return safe driver defaults.
- Dependencies: `xe_defaults.h`, `xe_hw_engine_types.h`, `xe_module.h`.
- Integration role: lets probe and initialization code read optional pre-bind policy without directly depending on configfs internals.
- Risks: behavior changes silently with Kconfig; callers need to understand that disabled-configfs builds always see baked-in defaults.
- Study notes: the stub section documents the effective fallback policy: all GTs/engines allowed, PSMI off, survivability off, default VF policy.
