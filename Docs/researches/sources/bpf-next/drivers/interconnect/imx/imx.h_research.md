# Research: sources/bpf-next/drivers/interconnect/imx/imx.h

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/imx/imx.h`
- Purpose: shared ABI/header for i.MX ICC descriptors, constants, and registration helpers.
- Important symbols/configuration: defines NoC register offsets, mode constants, `struct imx_icc_provider`, adjustment descriptor `imx_icc_node_adj_desc`, topology descriptor `imx_icc_node_desc`, and register setting descriptor `imx_icc_noc_setting`. Helper macros `DEFINE_BUS_INTERCONNECT`, `DEFINE_BUS_MASTER`, `DEFINE_BUS_SLAVE` generate static node tables.
- Dependencies/integration: used by common `imx.c` and per-SoC topology files; embeds generic `struct icc_provider`.
- Risks/study notes: `icc_onecell_data` indexing in common code uses raw node IDs, so per-SoC IDs must stay dense enough for allocation size and consistent with DT bindings.
