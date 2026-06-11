# Research: sources/bpf-next/drivers/input/rmi4/rmi_f01.c

Source group: `group-002028-58a223526bd9`
Grouped report: `Docs/researches/groups/group-002028-58a223526bd9_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_f01.c`
- Purpose: handler for mandatory RMI Function 01, responsible for device identity/properties, base power-management controls, sysfs exposure, reset detection, and suspend/resume sleep-mode programming.
- Important symbols/config: property parsing in `rmi_f01_read_properties()`, probe/config path `rmi_f01_probe()/rmi_f01_config()`, power-management bits (`RMI_F01_CTRL0_*`), status helpers (`RMI_F01_STATUS_*`), sysfs attributes for manufacturer/date/product/firmware/package IDs, and `rmi_f01_attention()`.
- Dependencies/integration/risk: depends on `rmi_driver`, OF-backed platform power settings, and being present on every device; integrates as the anchor function that marks the device configured and triggers full reset reconfiguration when `UNCONFIGURED` status is seen; risk areas are variable query-layout parsing, write ordering during probe, sleep-mode restoration semantics, and the centrality of F01 to the rest of the subsystem if configuration or reset handling goes wrong.
