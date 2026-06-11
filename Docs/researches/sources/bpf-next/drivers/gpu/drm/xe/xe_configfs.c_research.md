# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_configfs.c

Source group: `group-001832-e868ca13ed30`
Grouped report: `Docs/researches/groups/group-001832-e868ca13ed30_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_configfs.c`
- Purpose: exposes a configfs subsystem `xe/` for pre-bind per-device configuration.
- Important symbols/configuration: `struct xe_config_group_device`, `device_defaults`, configfs attributes for `survivability_mode`, `gt_types_allowed`, `engines_allowed`, `enable_psmi`, context-restore batch buffers, and SR-IOV `max_vfs` / `admin_only_pf`; parsing helpers `lookup_engine_info()`, `parse_engine()`, `parse_wa_bb_lines()`, `wa_bb_store()`.
- Dependencies: Linux configfs/PXI APIs, Xe device descriptors, GT/engine enums, MI command encoding (`MI_LOAD_REGISTER_IMM`), SR-IOV mode helpers, module defaults.
- Integration role: stores device-specific policy before probe. Probe-time code can query whether to enable survivability mode, which GTs/engines to expose, whether PSMI is enabled, and what context-restore test commands to inject.
- Risks: attributes are rejected once the PCI device is already bound; parsing is strict and input-format-sensitive. Context-restore BB configuration can taint behavior and is clearly for testing/debugging, not normal operation.
- Study notes: the file is both interface and parser. The batch-buffer path is especially important: it translates human-readable configfs text into per-engine-class u32 command streams.
