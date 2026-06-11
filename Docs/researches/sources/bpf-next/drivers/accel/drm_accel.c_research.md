# Research: sources/bpf-next/drivers/accel/drm_accel.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/drm_accel.c`
- Purpose: DRM core support for accelerator minors: class/device registration, debugfs, and `accel_open()` plumbing.
- Key symbols/config: `accel_minors_xa`, `accel_class`, `accel_debugfs_register()`, `accel_set_device_instance_params()`, `accel_open()`, `accel_core_init()/exit()`.
- Dependencies/integration: generic infrastructure used by accelerator drivers like AMD XDNA and Ethos-U through `DEFINE_DRM_ACCEL_FOPS`/`accel_open`.
- Risks/study notes: stub open swaps file operations dynamically via `replace_fops`; any driver relying on shared `f_mapping` or open-count semantics inherits this behavior.
