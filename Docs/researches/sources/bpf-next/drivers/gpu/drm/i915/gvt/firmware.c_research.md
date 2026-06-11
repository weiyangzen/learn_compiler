# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/firmware.c

Source group: `group-001686-764232cd00dc`
Grouped report: `Docs/researches/groups/group-001686-764232cd00dc_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/firmware.c`
- Purpose: loads or synthesizes a “golden hardware state” blob containing config-space and MMIO snapshots for GVT.
- Important symbols: `struct gvt_firmware_header` defines the on-disk/sysfs binary format; `verify_firmware()` checks magic, version, CRC, sizes, and PCI IDs; `intel_gvt_load_firmware()` requests `i915/gvt/vid_...golden_hw_state`, falls back to sysfs exposure if unavailable/invalid; `expose_firmware_sysfs()` builds a binary sysfs file from live initial state; `intel_gvt_free_firmware()` frees memory and removes sysfs exposure when appropriate.
- Dependencies: kernel firmware loader APIs, CRC32, sysfs binary attributes, `i915->vgpu.initial_cfg_space` / `initial_mmio`, and `intel_gvt_device_info` sizing.
- Integration role: provides the baseline MMIO/config image used by GVT initialization paths when a prebuilt firmware blob exists, while preserving a fallback path that exposes the live-generated state for collection.
- Risks: `intel_gvt_load_firmware()` returns success even when firmware request/verification fails and only sysfs exposure is used; that is intentional fallback behavior but easy to misread as a successful firmware load. Buffer sizing and offsets are tightly coupled to `intel_gvt_device_info`.
- Study notes: the “firmware” here is not microcode; it is a serialized golden register/config snapshot with a small private header.
