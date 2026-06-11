# Research: sources/bpf-next/drivers/interconnect/imx/imx.c

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/imx/imx.c`
- Purpose: shared i.MX ICC provider implementation, including node creation, optional NoC register programming, and PM QoS frequency requests tied to aggregated bandwidth.
- Important symbols/configuration: private `struct imx_icc_node` carries descriptor, optional NoC setting, `qos_dev`, and PM QoS request; `imx_icc_node_set()` programs NoC priority/mode registers for supported fixed-mode settings and converts `avg_bw + peak_bw` into `DEV_PM_QOS_MIN_FREQUENCY`; `imx_icc_register()` allocates onecell data, maps NoC registers if settings are present, registers nodes/links, and then registers the provider.
- Dependencies/integration: depends on generic ICC core plus `dev_pm_qos_*`, OF phandle lookup, `of_find_device_by_node`, and optional MMIO via `devm_of_iomap`. Per-SoC files contribute node descriptors and optional `imx_icc_noc_setting[]`.
- Risks/study notes: `imx_icc_node_add()` detects duplicate node creation by checking `node->data` after `icc_node_create()`, implying precreated placeholder nodes can exist. `imx_icc_node_init_qos()` logs `%pOF` after `of_node_put(dn)`, so reasoning about pointer lifetime is worth checking. Only fixed and unconfigured NoC modes are handled here.
