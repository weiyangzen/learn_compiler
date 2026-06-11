# Research: sources/bpf-next/drivers/net/can/cc770/cc770_platform.c

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/cc770/cc770_platform.c`
Platform-bus wrapper for CC770 with both OF and legacy platform-data configuration paths. Key symbols are `cc770_get_of_node_data()`, `cc770_get_platform_data()`, and `cc770_platform_probe()`, which map resources, derive `cpu_interface`/`bus_config`/`clkout`, and then hand off to `register_cc770dev()`. Integration is via platform resources and DT properties such as `bosch,external-clock-frequency`, `bosch,clock-out-frequency`, and several bus wiring booleans; it depends on `include/linux/can/platform/cc770.h` bit definitions. Risk: `cc770_get_platform_data()` scales `can.clock.freq` based on `priv->cpu_interface` before assigning `pdata->cir`, which looks like a sequencing bug if `CPUIF_DSC` is expected from platform data.
