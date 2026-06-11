# Research: sources/bpf-next/drivers/hwmon/yogafan.c

Source group: `group-001900-f9823a0e8e74`
Grouped report: `Docs/researches/groups/group-001900-f9823a0e8e74_research.md`

## `sources/bpf-next/drivers/hwmon/yogafan.c`
Platform hwmon driver for Lenovo Yoga/Legion/IdeaPad laptops that reads EC-exposed ACPI integers and exports fan RPM via the modern `hwmon_ops` API. Distinctive logic lives in `apply_rllag_filter()`, which implements a first-order lag with slew-rate limiting and reset behavior based on sample timing; model-specific EC paths come from DMI-selected `yogafan_config` entries. Dependencies are ACPI, DMI, ktime/math64, and devm hwmon registration with per-channel visibility. Main study points are the filter semantics and the DMI/ACPI handle discovery path; correctness hinges more on firmware method availability and time-based smoothing than on raw register access.
