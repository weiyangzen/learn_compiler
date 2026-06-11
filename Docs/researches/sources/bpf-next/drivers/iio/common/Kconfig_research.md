# Research: sources/bpf-next/drivers/iio/common/Kconfig

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/Kconfig`
Top-level Kconfig aggregator for IIO common subdirectories. It has no logic beyond `source` inclusion order for `cros_ec_sensors`, `hid-sensors`, `inv_sensors`, `ms_sensors`, `scmi_sensors`, `ssp_sensors`, and `st_sensors`. Integration role is menu composition for shared IIO infrastructure. Study note: changes here affect visibility only, not linkage.
