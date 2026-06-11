# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_sysfs.h

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_sysfs.h`
- Purpose: minimal declaration for sysfs initialization.
- Important symbols: `ivpu_sysfs_init(struct ivpu_device *vdev)`.
- Dependencies: includes `ivpu_drv.h` to expose `struct ivpu_device`.
- Integration role: lets probe/setup code register the attribute group.
- Risks: none visible beyond ordinary init ordering.
- Study notes: intentionally tiny header.
