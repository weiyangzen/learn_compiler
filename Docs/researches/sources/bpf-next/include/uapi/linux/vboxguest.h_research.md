# Research: sources/bpf-next/include/uapi/linux/vboxguest.h

Source group: `group-003883-1abad3ffbfa3`
Grouped report: `Docs/researches/groups/group-003883-1abad3ffbfa3_research.md`

## `sources/bpf-next/include/uapi/linux/vboxguest.h`
Purpose: Linux ioctl UAPI for the VirtualBox guest additions driver.

- Important symbols: `struct vbg_ioctl_hdr`, `VBG_IOC_VERSION`, per-ioctl payload structs (`vbg_ioctl_driver_version_info`, `vbg_ioctl_hgcm_connect`, `vbg_ioctl_hgcm_disconnect`, `vbg_ioctl_hgcm_call`, `vbg_ioctl_wait_for_events`, `vbg_ioctl_change_filter`, `vbg_ioctl_acquire_guest_caps`, `vbg_ioctl_set_guest_caps`, `vbg_ioctl_check_balloon`, `vbg_ioctl_write_coredump`), and the `VBG_IOCTL_*` macros.
- Dependencies: `asm/bitsperlong.h`, `linux/ioctl.h`, `linux/vbox_err.h`, `linux/vbox_vmmdev_types.h`.
- Integration role: wraps VMMDev/HGCM operations in Linux ioctls, with a common header mirroring the VMMDev request header to reduce duplicate validation.
- Risks: mixed in/out union payloads require the caller to populate the correct side. `rc` in `vbg_ioctl_hdr` uses VirtualBox status codes, not Linux errno. HGCM call layout depends on process bitness via different ioctl numbers and trailing parameter arrays.
- Study notes: this header is the practical userspace entry point; the most important recurring pattern is `vbg_ioctl_hdr` followed by a unioned request/response body.
