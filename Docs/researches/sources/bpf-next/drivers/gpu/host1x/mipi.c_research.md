# Research: sources/bpf-next/drivers/gpu/host1x/mipi.c

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/mipi.c`
Implements a tiny provider/consumer shim for Tegra MIPI calibration: global provider registration, request/free of a `tegra_mipi_device`, and passthrough helpers for enable/disable/start/finish calibration ops. Dependencies are DT phandles, platform devices, and `linux/tegra-mipi-cal.h`. Integration role: separate platform driver registered alongside host1x in `dev.c`. Risks/study notes: only one provider is supported globally, and request matching is strict on the provider node.
