# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_device_info.c

Source group: `group-001693-9697536ff9fa`
Grouped report: `Docs/researches/groups/group-001693-9697536ff9fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_device_info.c`
- Purpose: runtime/device-info initialization and reporting for i915 platforms, subplatforms, IP versions, and selected capability adjustments.
- Important symbols: `intel_platform_name()`, `intel_device_info_print()`, `intel_device_info_runtime_init_early()`, `intel_device_info_runtime_init()`, `intel_device_info_driver_create()`, plus helpers `intel_device_info_subplatform_init()` and `intel_ipver_early_init()`.
- Dependencies/configuration: depends on PCI device IDs, runtime/platform macros, GMD register access through direct PCI BAR mapping, stepping info, and VT-d runtime checks.
- Integration role: bridges static match tables and runtime-discovered facts. It populates `intel_runtime_info`, platform masks, IP version/release, and adjusts features such as `ppgtt_type`.
- Risks: early IP-version reads happen before normal MMIO setup and rely on BAR0 direct mapping; subplatform masking must stay in sync with enum definitions; Meteor Lake has an explicit zero-version workaround.
- Study notes: separate “driver create” static copy, “runtime init early” pre-MMIO probing, and later “runtime init” adjustments. That staging matters.
