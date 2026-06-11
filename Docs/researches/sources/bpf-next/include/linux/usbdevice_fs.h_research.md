# Research: sources/bpf-next/include/linux/usbdevice_fs.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/usbdevice_fs.h`
Purpose: kernel-side wrapper around usbdevfs UAPI plus compat struct translations. Important symbols: 32-bit compat versions of ctrl/bulk/disconnectsignal/urb/ioctl structs under `CONFIG_COMPAT`. Dependencies: `uapi/linux/usbdevice_fs.h`, compat types. Integration role: supports 32-bit userspace on 64-bit kernels for usbfs ioctls and URB submission. Risks: compat layout must exactly match userspace ABI expectations, especially pointer fields and flexible array placement in `usbdevfs_urb32`. Study notes: this header is thin by design; real ioctl numbers/layout live in the UAPI include.
