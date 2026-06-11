# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/isp.h

Source group: `group-002220-de733026503a`
Grouped report: `Docs/researches/groups/group-002220-de733026503a_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/isp.h`
Purpose: central shared header for OMAP3 ISP core types, enums, register accessors, and cross-module APIs.

Important symbols/configuration:
- Enumerates MMIO regions, SBL resources, subclock resources, revision IDs, and PHY types.
- Defines `struct isp_device`, which aggregates MMIO bases, clocks, notifier/media state, IOMMU mapping, submodule instances, and resource bitmasks.
- Provides inline register access helpers: `isp_reg_readl()`, `isp_reg_writel()`, `isp_reg_clr()`, `isp_reg_set()`, `isp_reg_clr_set()`.
- Declares pipeline, clock/resource, and entity-registration APIs used across the subsystem.

Dependencies/integration:
- Pulls in media entity/async/V4L2 core plus all major internal module headers.
- `struct isp_async_subdev` stores parsed bus configuration per remote sensor endpoint.

Risks:
- `isp_device` is the shared mutable backbone of the subsystem; many concurrency and lifetime rules are only implicit in callers.
- Raw `__raw_readl/__raw_writel` accessors mean ordering/flush behavior must be handled by higher-level code such as `omap3isp_flush()`.

Study notes:
- Best reference for subsystem topology and ownership.
- The helper `isp_pad_buffer_type()` is a small but useful clue for how pads map to capture/output video node types.
