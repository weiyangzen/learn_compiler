# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/device.h

Source group: `group-001980-4cecfae3f60f`
Grouped report: `Docs/researches/groups/group-001980-4cecfae3f60f_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/device.h`
- Purpose: public declarations for the cdev/class helpers in `device.c`.
- Important symbols: `hfi1_cdev_init()`, `hfi1_cdev_cleanup()`, `class_name()`, `dev_init()`, `dev_cleanup()`.
- Dependencies: relies on Linux device/cdev types through includers.
- Integration role: thin interface used by other HFI1 compilation units.
- Risks: none beyond keeping prototypes synchronized with `device.c`.
- Study notes: no standalone logic here.
