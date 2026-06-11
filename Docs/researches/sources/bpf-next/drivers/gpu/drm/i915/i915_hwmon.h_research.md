# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_hwmon.h

Source group: `group-001690-b3676bad382f`
Grouped report: `Docs/researches/groups/group-001690-b3676bad382f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_hwmon.h`
Purpose: public interface for hwmon registration and temporary PL1 disable/restore during reset flows. Important configuration: all functions become no-op inline stubs when `CONFIG_HWMON` is unreachable. Integration role: lets the broader driver call hwmon hooks unconditionally without sprinkling `#ifdef`s. Study note: the header exposes only lifecycle/control entry points, not the telemetry internals.
