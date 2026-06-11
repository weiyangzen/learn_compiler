# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_getparam.c

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_getparam.c`
Purpose and integration: implements legacy/new `I915_GETPARAM` uAPI queries for userspace feature discovery.

Important symbols/config: the switch in `i915_getparam_ioctl()` returns PCI IDs/revision, fence counts, engine presence, LLC/WT/PPGTT/scheduler capabilities, secure batch support, command parser version, EU/subslice counts, reset capability, HuC/PXP/MMAP/perf/timestamp data, and many “always true” GEM/execbuf-era feature bits. Some params are rejected outright (`-ENODEV` for old UMS/DRI1 values, `-EINVAL` for unsupported topology params on newer platforms).

Risks and study notes: this file is uAPI surface, so behavior stability matters. Several values are capability- and privilege-dependent (`CAP_SYS_ADMIN`, GuC submission, engine presence). Comments explicitly note places where “always true” is an implementation shortcut that would need revisiting if hardware variance appears.
