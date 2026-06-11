# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-syscfg-configfs.c

Source group: `group-001903-037b207e257e`
Grouped report: `Docs/researches/groups/group-001903-037b207e257e_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-syscfg-configfs.c`
- Purpose: configfs frontend for system-wide CoreSight configuration/features (“syscfg”) management.
- Important symbols: dynamic configfs type allocator `cscfg_create_ci_type()`, configuration view attributes (`description`, `feature_refs`, `enable`, `preset`, preset `values`), feature view attributes (`description`, `matches`, `nr_params`), parameter `value` attribute, and group-registration APIs `cscfg_configfs_add_config/feature()` plus subsystem init/release.
- Dependencies: configfs, `coresight-config.h` descriptor structures, manager device access via `cscfg_device()`, and backend mutators such as `cscfg_config_sysfs_activate()`, `cscfg_config_sysfs_set_preset()`, `cscfg_update_feat_param_val()`, `cscfg_get_named_feat_desc()`.
- Integration role: exposes loaded feature/config descriptors as a writable tree under the `cs-syscfg` subsystem. It is only presentation/control; actual matching/loading/programming lives in `coresight-syscfg.c`.
- Risks: heavy use of devm allocations for configfs objects ties object lifetime to the manager device rather than configfs unregister timing; partial failures while creating nested preset/param groups return errors but do not show explicit local rollback.
- Study notes: because configfs callbacks get only the containing item, parameters are represented as subdirectories with a `value` file rather than dynamically generated per-attribute files.
