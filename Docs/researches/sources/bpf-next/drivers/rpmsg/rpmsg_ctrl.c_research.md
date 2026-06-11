# Research: sources/bpf-next/drivers/rpmsg/rpmsg_ctrl.c

Source group: `group-003141-1ec4dada7e24`
Grouped report: `Docs/researches/groups/group-003141-1ec4dada7e24_research.md`

## `sources/bpf-next/drivers/rpmsg/rpmsg_ctrl.c`
- Purpose: `/dev/rpmsg_ctrl*` control-plane device for creating endpoints or backend channels from userspace.
- Important symbols: `rpmsg_ctrldev` with backing `rpmsg_device`, cdev/device, and `ctrl_lock`. `rpmsg_ctrldev_ioctl()` handles `RPMSG_CREATE_EPT_IOCTL`, `RPMSG_CREATE_DEV_IOCTL`, and `RPMSG_RELEASE_DEV_IOCTL`.
- Core logic: userspace passes `struct rpmsg_endpoint_info`, which is translated into `rpmsg_channel_info`. Create-endpoint calls `rpmsg_chrdev_eptdev_create()`. Create/release-device delegate to backend `rpmsg_create_channel()` / `rpmsg_release_channel()`.
- Dependencies/integration: depends on RPMsg core and rpmsg-char helpers. The driver has no ID table; backends bind it by registering pseudo-devices with driver override `"rpmsg_ctrl"`.
- Risks: ioctl copies `rpmsg_endpoint_info` from userspace before validating the command, so every supported ioctl expects that payload shape. Removal serializes against ioctls, then destroys all child endpoint devices.
- Study notes: this is the userspace entry point for “out-of-band” endpoint/channel management; it complements rather than replaces `rpmsg_char.c`.
