# Research: sources/bpf-next/include/linux/fsi.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fsi.h`
Purpose: public FSI bus device/driver model.
Key symbols/config: `struct fsi_device`, driver data accessors, device I/O primitives (`fsi_device_read/write/peek`), `struct fsi_device_id`, `struct fsi_driver`, `module_fsi_driver()`, direct slave APIs, device-type enum, and dynamic minor allocation helpers.
Dependencies/integration: plugs into Linux device model via embedded `struct device`; specific clients like OCC/SBEFIFO sit on top.
Risks/study notes: address/size fields are bus-resource level, not opaque handles. Driver/device matching is simple engine_type/version matching, with `FSI_VERSION_ANY` convenience macros.
