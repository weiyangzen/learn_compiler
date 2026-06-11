# Research: sources/bpf-next/drivers/interconnect/imx/imx8mm.c

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/imx/imx8mm.c`
- Purpose: static topology definition and platform driver for i.MX8MM interconnect.
- Important symbols/configuration: defines DRAM and main NOC adjustment factors (`bw_div = 16`), then a flattened `nodes[]` graph using the macros from `imx.h`; probe is a one-liner to `imx_icc_register(..., NULL)`.
- Dependencies/integration: depends on DT binding IDs from `<dt-bindings/interconnect/imx8mm.h>` and the shared i.MX registration path. No NoC settings table means only PM QoS-style scaling is used.
- Risks/study notes: topology is intentionally simplified versus the full hardware bus graph; skipped/merged NICs mean path granularity is coarse by design.
