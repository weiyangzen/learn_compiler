# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_cfg.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_cfg.c`
In-kernel device configuration database. It maintains per-device sections and key/value entries with rwsem protection, exposes a debugfs seqfile view, and provides add/remove/query helpers (`adf_cfg_dev_add`, `adf_cfg_section_add`, `adf_cfg_add_key_value_param`, `adf_cfg_get_param_value`). Dependencies are minimal: lists, debugfs, and the common device struct. Integration role: all device-service selection and many runtime tunables flow through this mini config store. Risks: key updates are delete-and-readd; value formatting depends on caller-supplied `enum adf_cfg_val_type`; no explicit validation beyond type handling.
