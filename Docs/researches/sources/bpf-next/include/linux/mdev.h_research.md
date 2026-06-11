# Research: sources/bpf-next/include/linux/mdev.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/mdev.h`
Declares the mediated device core API used for virtual devices backed by a parent device. Important pieces are `struct mdev_device`, `struct mdev_type`, `struct mdev_parent`, `struct mdev_driver`, plus registration helpers for parents and drivers.
Dependencies include the device core and UUIDs. Integration role is VFIO/mdev-style virtualization infrastructure; study notes: understand the split between parent registration and per-type sysfs exposure, and watch the synchronization story around `unreg_sem`, `available_instances`, and `active` device lifetime.
