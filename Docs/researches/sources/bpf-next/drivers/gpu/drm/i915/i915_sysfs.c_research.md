# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_sysfs.c

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_sysfs.c`
- Purpose: sysfs setup/teardown, mainly L3 parity remap binary attributes and GT/error subdirectories.
- Important symbols/config: `kdev_minor_to_i915()`, `l3_access_valid()`, `i915_l3_read()/write()`, bin attributes `dpf_attrs` and `dpf_attrs_1`, `i915_setup_sysfs()`, `i915_teardown_sysfs()`.
- Dependencies/integration: uses DRM minor/device wiring, context list locking, GT sysfs creation, engine sysfs setup, and GPU error sysfs helpers.
- Risks: L3 parity remap writes allocate/replace shared remap buffers under `i915->gem.contexts.lock`; updates are deferred until context switch, not applied immediately. Access is restricted to platforms with L3 DPF and aligned u32 offsets.
- Study notes: slice handling is encoded in `bin_attribute.private`; only slice 1 gets a separate attribute when `NUM_L3_SLICES(dev_priv) > 1`.
