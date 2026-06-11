# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx-scmi.c

Source group: `group-002997-d0649589d596`
Grouped report: `Docs/researches/groups/group-002997-d0649589d596_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx-scmi.c`
Implements an i.MX pinctrl controller backed by the SCMI pinctrl protocol rather than local MMIO: it builds a `pinctrl_desc` dynamically from firmware-reported pin names, parses `fsl,pins` DT entries into `PIN_MAP_TYPE_CONFIGS_PIN` maps, and routes get/set operations through `scmi_pinctrl_proto_ops`. Key details are the SCMI config IDs (`IMX_SCMI_PIN_MUX`, `..._CONFIG`, `..._DAISY_*`, `..._EXT`), platform allowlist and `daisy_off` logic, and deferred mux programming via `set_mux()` returning 0; visible risks include the `static` process-wide `daisy_off`, lack of cleanup for per-map `configs` allocations in `dt_free_map()`, and strict dependence on firmware pin numbering/naming.
