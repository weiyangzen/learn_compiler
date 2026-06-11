# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/isp.c

Source group: `group-002220-de733026503a`
Grouped report: `Docs/researches/groups/group-002220-de733026503a_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/isp.c`
Purpose: core OMAP3 ISP driver that owns clocks, MMIO/resource mapping, IRQ handling, power management, media-graph registration, async sensor binding, and pipeline stream orchestration.

Important symbols/configuration:
- `isp_res_maps[]` maps ISP revision IDs to sub-block MMIO offsets and PHY type.
- `isp_xclk_*` implements two ISP-provided external clocks (`cam_xclka`/`cam_xclkb`) as clk providers backed by ISP divider registers.
- `isp_isr()` is the top-level IRQ dispatcher for CSI2, CCP2, CCDC, preview, resizer, AEWB/AF/hist, plus SBL overflow handling.
- `omap3isp_pipeline_set_stream()` and helpers enable/disable full media pipelines by walking upstream entities and synchronizing module stop conditions.
- Probe path reads revision, resets hardware, attaches IOMMU, registers entities/links, parses OF endpoints, and registers async subdevices.

Dependencies/integration:
- Deeply tied to V4L2 media-controller infrastructure, async notifier/fwnode graph parsing, OMAP DSS/IOMMU/clock/regulator/syscon APIs, and all submodule drivers listed in the Makefile.
- `isp_parse_of_endpoints()` bridges DT endpoints into `isp_bus_cfg` structures used later for media links and interface configuration.
- PM callbacks split work across `prepare/suspend/resume/complete` to stop pipelines before sensor suspend while preserving clock dependencies.

Risks:
- Probe/remove unwind is complex: clocks, reset state, IOMMU mapping, entity registration, notifier registration, and module init all have layered cleanup.
- Pipeline disable tolerates stop failures but marks entities or whole ISP as needing reset; regressions may appear only on repeated start/stop cycles.
- Resource map selection is revision-dependent; wrong offsets would corrupt all MMIO access.

Study notes:
- This file is the subsystem control plane. Read it before module files to understand ownership, lifetimes, and graph topology.
- The distinction between ISP refcounting (`omap3isp_get/put`) and per-pipeline stream state is important.
