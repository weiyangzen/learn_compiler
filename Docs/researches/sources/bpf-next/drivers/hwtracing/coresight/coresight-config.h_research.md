# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-config.h

Source group: `group-001901-0268a5f76424`
Grouped report: `Docs/researches/groups/group-001901-0268a5f76424_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-config.h`
- Purpose: Public data model for CoreSight configuration management: feature descriptors, config descriptors, per-device loaded instances, and helper APIs.
- Important symbols: register type flags `CS_CFG_REG_TYPE_*`; match flags `CS_CFG_MATCH_CLASS_*`; `CS_CFG_CONFIG_PRESET_MAX` ties preset count to perf config bit allocation; main structs are `cscfg_feature_desc`, `cscfg_config_desc`, `cscfg_feature_csdev`, and `cscfg_config_csdev`.
- Integration role: this header is the contract between static descriptor authors, device-specific feature loaders, syscfg/configfs layers, and runtime enable/disable helpers.
- Dependencies: relies on `linux/coresight.h`, `linux/types.h`, `config_group`, `dev_ext_attribute`, and CoreSight device types.
- Study notes/risk: `struct cscfg_regval_desc` packs bitfields plus a union, so consumers must respect the interpretation flags carefully; config preset storage is a flat `u64` array with manual indexing.
