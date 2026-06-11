# Research: sources/bpf-next/drivers/interconnect/imx/imx8mp.c

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/imx/imx8mp.c`
- Purpose: i.MX8MP topology plus per-node NoC priority register configuration.
- Important symbols/configuration: large `noc_setting_nodes[]` table keyed by binding IDs programs fixed priorities and optional `ext_control`; several interconnect nodes are explicitly marked `IMX_NOC_MODE_UNCONFIGURED`; probe passes both `nodes[]` and `noc_setting_nodes` into `imx_icc_register()`.
- Dependencies/integration: relies on shared `imx.c` support for MMIO NoC programming and PM QoS, plus `<dt-bindings/interconnect/fsl,imx8mp.h>`.
- Risks/study notes: settings table is sparse-by-index and keyed by numeric node IDs, so binding changes are dangerous. Unsupported modes in common code fail with `-EOPNOTSUPP`.
