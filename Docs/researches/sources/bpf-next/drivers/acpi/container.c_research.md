# Research: sources/bpf-next/drivers/acpi/container.c

Source group: `group-001031-c2b46ce883b1`
Grouped report: `Docs/researches/groups/group-001031-c2b46ce883b1_research.md`

## `sources/bpf-next/drivers/acpi/container.c`
- ACPI generic container support: registers an ACPI scan handler for container/root-bridge style IDs and, when `CONFIG_ACPI_CONTAINER` is enabled, creates `container_dev` instances with offline/hotplug behavior.
- Key pieces are `container_device_ids`, `container_device_attach()/detach()`, `acpi_container_offline()` using `acpi_dev_for_each_child()`, and the `acpi_scan_handler` configuration with `demand_offline` and `notify_online`.
- Integration/risk notes: behavior is configuration-dependent; with container support enabled it bridges ACPI namespace objects into the generic container subsystem, while the offline decision only inspects child ACPI devices visible here and skips dock stations.
