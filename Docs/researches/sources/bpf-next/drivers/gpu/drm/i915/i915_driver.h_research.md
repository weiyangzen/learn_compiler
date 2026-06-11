# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_driver.h

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_driver.h`
Purpose and integration: small public header for the driver entrypoints used by neighboring i915 code. It exposes probe/remove/shutdown, switcheroo suspend/resume, PM ops, IOMMU status printing, and the display parent interface accessor.

Important symbols/config: `DRIVER_NAME` and `DRIVER_DESC` are shared identifiers; `extern const struct dev_pm_ops i915_pm_ops` ties into PCI/device PM registration; `i915_driver_parent_interface()` exports the callback table defined in `i915_driver.c`.

Risks and study notes: this header is intentionally thin; the substantive semantics live in `i915_driver.c`. When tracing integration, pair each declaration here with its lifecycle stage there.
