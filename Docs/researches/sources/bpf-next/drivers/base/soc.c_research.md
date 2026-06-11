# Research: sources/bpf-next/drivers/base/soc.c

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/base/soc.c`
- Purpose: generic SoC identification/registration support exposing machine/family/revision/serial/soc_id via sysfs and match helpers.
- Important symbols/config: `struct soc_device`, `soc_device_register()/unregister()`, `soc_device_match()`, `soc_attr_read_machine()`, `soc_bus_type`, global `early_soc_dev_attr`.
- Dependencies: device core, sysfs attribute groups, `ida` for unique `socN` names, OF helper `of_machine_read_model()`, glob matching for attribute-based lookup.
- Integration role: platform code registers a `soc_device_attribute`; consumers can later match against wildcarded SoC descriptors instead of DT compatibles.
- Risks/study notes: only one pre-bus-registration deferred `early_soc_dev_attr` is supported; visibility of sysfs files depends on non-NULL strings; unregister path clears the global early pointer, so ordering matters if early registration is used.
