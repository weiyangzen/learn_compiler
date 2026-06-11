# Research: sources/bpf-next/drivers/usb/gadget/legacy/inode.c

Source group: `group-003421-772ad4e913cd`
Grouped report: `Docs/researches/groups/group-003421-772ad4e913cd_research.md`

## `sources/bpf-next/drivers/usb/gadget/legacy/inode.c`
- Purpose: implements `gadgetfs`, a userspace-facing filesystem that exposes EP0 as `/dev/gadget/$CHIP` and non-control endpoints as files, letting userspace configure descriptors, handle control requests, and perform sync/AIO endpoint I/O.
- Important symbols/config: `struct dev_data` owns EP0/device state, event queue, descriptors, gadget binding, and ep0 scratch/request state; `struct ep_data` tracks each endpoint file, descriptor pair, request, and state; state machines are `enum ep0_state` and `enum ep_state`; `default_uid/default_gid/default_perm` are module params controlling created inode ownership/mode.
- Dependencies/integration: bridges VFS (`file_operations`, mount/superblock lifecycle) with the USB gadget core (`usb_gadget_driver`, `usb_ep_*`, `usb_gadget_register_driver()`); delegates unknown EP0 requests to userspace through `usb_gadgetfs_event` and per-endpoint descriptor writes.
- Risks: heavy lock/state interaction across `dev->lock`, endpoint mutexes, wait queues, and async completion paths; event queue is tiny (`N_EVENT=5`) and can discard older events; several comments acknowledge races around setup aborts and concurrent EP0 readers; endpoint configuration trusts userspace-provided descriptors apart from basic shape checks.
- Study notes: trace `dev_config()` -> `gadgetfs_bind()` -> `activate_ep_files()` for bring-up, `gadgetfs_setup()` for kernel-vs-userspace EP0 handling split, and `ep_{read,write}_iter()`/`ep_aio*()` for data-path behavior and cancellation semantics.
