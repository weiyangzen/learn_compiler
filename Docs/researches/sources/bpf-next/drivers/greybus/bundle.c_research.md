# Research: sources/bpf-next/drivers/greybus/bundle.c

Source group: `group-001850-3d57c64145e0`
Grouped report: `Docs/researches/groups/group-001850-3d57c64145e0_research.md`

## `sources/bpf-next/drivers/greybus/bundle.c`
Greybus bundle device implementation. It adds bundle sysfs attributes (`bundle_class`, `bundle_id`, mutable `state`), defines `greybus_bundle_type`, constructs bundle devices with `gb_bundle_create/add/destroy`, and on PM uses either driver runtime callbacks or bulk connection enable/disable plus remote control-protocol suspend/resume.

Dependencies are the Linux device model, Greybus control/connection APIs, and trace hooks. Risks: `state_store` accepts arbitrary userspace strings into heap storage, PM behavior forks depending on whether the bound driver has runtime PM ops, and duplicate bundle IDs are only checked per interface at creation time.
