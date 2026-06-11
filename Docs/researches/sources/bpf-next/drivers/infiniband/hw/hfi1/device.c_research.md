# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/device.c

Source group: `group-001980-4cecfae3f60f`
Grouped report: `Docs/researches/groups/group-001980-4cecfae3f60f_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/device.c`
- Purpose: character-device/class registration layer for HFI1 device nodes.
- Important symbols/config: two classes, `class` (`hfi1`, mode `0600`) and `user_class` (`hfi1_user`, mode `0666`); `hfi1_cdev_init()` creates the `cdev` and matching device node; `dev_init()` allocates the chrdev region and registers both classes.
- Dependencies: Linux `cdev`, `device`, `fs`; internal constants like `HFI1_NMINORS` and `DRIVER_NAME` from `hfi.h`.
- Integration role: provides the base device-node plumbing used by the rest of the driver to expose kernel-only and user-accessible minors.
- Risks: permission policy is intentionally wide for `hfi1_user` devices. Error handling is conventional but split across class/device registration, so caller cleanup order matters.
- Study notes: `class_name()` is reused by `debugfs.c` to build per-device debugfs directory names.
