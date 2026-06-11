# Research: sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/intel_uncore.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/intel_uncore.h`
Implements a substantial i915-uncore compatibility layer on top of xe MMIO accessors. Important symbols are `to_intel_uncore()`, `__compat_uncore_to_mmio()`, read/write helpers for 8/16/32/64-bit access, RMW helpers, and a stubbed `intel_uncore_arm_unclaimed_mmio_detection()` returning `false`; dependencies are xe device/mmio headers plus i915 register definitions. Integration role is enabling reused display/i915-style MMIO code to operate on xe root-tile MMIO; risks include root-tile-only assumptions, silent loss of unclaimed-MMIO detection, and the 64-bit read loop only retrying twice.
