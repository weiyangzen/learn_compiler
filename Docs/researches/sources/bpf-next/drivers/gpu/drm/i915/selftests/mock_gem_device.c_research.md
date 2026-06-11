# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/mock_gem_device.c

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/mock_gem_device.c`
Builds a synthetic i915 DRM device for selftests. `mock_gem_device()` allocates a fake PCI device, seeds driver parameters/device info, initializes display/runtime PM/memory regions/GT/uncore/GGTT/workqueues/context state, installs a single mock engine, and marks the device releasable; `mock_device_release()` performs the paired teardown; `mock_device_flush()` drains mock engines until requests retire. Dependencies span GT, region TTM, mock engine/GGTT/uncore/contexts, DRM managed allocation, PM domains, and display probing; integration role is a full in-kernel fixture for GEM/GT tests without actual hardware. Risks: heavy setup ordering, partial-init error unwinds, deliberate hacks like fake IOMMU disable and forced GT wakeref, plus comment-noted uncertainty about running selftests without display.
