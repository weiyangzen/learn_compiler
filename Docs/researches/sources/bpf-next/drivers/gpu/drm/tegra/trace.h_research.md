# Research: sources/bpf-next/drivers/gpu/drm/tegra/trace.h

Source group: `group-001811-7d7ea9cedbe5`
Grouped report: `Docs/researches/groups/group-001811-7d7ea9cedbe5_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/trace.h`
- Purpose: declares trace events for register reads/writes across Tegra DRM sub-blocks.
- Important symbols:
  - Event class `register_access`
  - Concrete events: `dc_*`, `hdmi_*`, `dsi_*`, `dpaux_*`, `sor_*`
  - Trace inclusion directives `TRACE_INCLUDE_PATH` / `TRACE_INCLUDE_FILE`
- Dependencies: `linux/tracepoint.h`, `struct device`, `dev_name()`.
- Integration role: gives low-level instrumentation hooks used by helpers such as `tegra_sor_readl()` / `tegra_sor_writel()`.
- Risks:
  - High-frequency register tracing can be expensive and noisy when enabled.
  - Relative `TRACE_INCLUDE_PATH` is build-sensitive by design, though this is a normal kernel pattern.
- Study notes: the event payload is minimal: device pointer, register offset, and 32-bit value.
