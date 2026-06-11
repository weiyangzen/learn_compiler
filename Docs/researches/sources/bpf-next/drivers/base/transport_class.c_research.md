# Research: sources/bpf-next/drivers/base/transport_class.c

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/base/transport_class.c`
- Purpose: generic transport-class infrastructure built on attribute containers.
- Important symbols/config: `transport_class_register()/unregister()`, `anon_transport_class_register()/unregister()`, `transport_setup/add/configure/remove/destroy_device()`, helper callbacks around `attribute_container_*`.
- Dependencies: class subsystem, attribute-container framework, optional statistics/encryption sysfs groups.
- Integration role: lets HBAs or similar controller subsystems attach transport-specific class devices and sysfs attributes to generic devices without hardwiring that logic into the core command layer.
- Risks/study notes: lifecycle is split across setup/add/configure/remove/destroy, so callers must preserve ordering; anonymous transport classes use a dummy callback sentinel to suppress class-device teardown behavior, which is subtle but intentional.
