# Research: sources/bpf-next/drivers/macintosh/macio_sysfs.c

Source group: `group-002069-87c7bab9d8de`
Grouped report: `Docs/researches/groups/group-002069-87c7bab9d8de_research.md`

## `sources/bpf-next/drivers/macintosh/macio_sysfs.c`
Purpose: sysfs attribute group for MacIO devices.

Important symbols/configuration: read-only attributes `name`, `type`, `compatible`, `modalias`, `devspec`; exported `macio_dev_groups[]`.

Dependencies: OF property helpers, platform/macIO device wrappers, device attribute APIs.

Integration role: attached as `dev_groups` on `macio_bus_type`, giving every MacIO device standard OF-derived identity attributes.

Risks: `compatible_show()` increments `buf` by cumulative `length`, which is unusual and worth verifying for correct pointer arithmetic; `type_show()` prints `of_node_get_device_type(dev->of_node)` without null guarding visible here.

Study notes: `modalias_show()` delegates to `of_device_modalias()`, so uevent and sysfs modalias are consistent.
