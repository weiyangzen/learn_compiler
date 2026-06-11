# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/media-dev.c

Source group: `group-002211-69d26baa03f6`
Grouped report: `Docs/researches/groups/group-002211-69d26baa03f6_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/media-dev.c`
- Purpose: top-level media-device orchestrator for Exynos camera pipelines; it discovers platform entities and sensors, creates media links, powers/streams pipelines, exposes sensor clocks, and mediates dynamic link changes.
- Important symbols: pipeline helpers (`fimc_pipeline_prepare()`, `fimc_pipeline_s_power()`, `__fimc_pipeline_s_stream()`), entity registration helpers, DT sensor parsing, link creation helpers, `fimc_md_link_notify()`, clock-provider support, async notifier callbacks, `fimc_md_probe()/remove()`.
- Dependencies/config: depends on all subdrivers in this subset (`fimc`, `fimc-lite`, `fimc-is`, `mipi-csis`), media-controller graph APIs, async subdev framework, OF graph parsing, and Linux clock framework.
- Integration role: this is the glue layer that turns independent capture/ISP/CSIS blocks plus sensors into a coherent media graph with power-ordering and stream-ordering rules.
- Risks: pipeline open/close intentionally never hard-fails when no sensor subdev is present, which helps configuration but can defer failures to stream time; link-notify walks active graphs and reopens/closes video pipelines around link changes, so graph-state correctness is critical.
- Study notes: default links are created by sensor order and entity order; FIMC-IS pipelines additionally enable `pxl_async1` writeback clock; user can switch between host-managed `vid-dev` and userspace-managed `sub-dev` configuration through the `subdev_conf_mode` sysfs attribute.
