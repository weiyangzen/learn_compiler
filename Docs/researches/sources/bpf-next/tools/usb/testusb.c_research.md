# Research: sources/bpf-next/tools/usb/testusb.c

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/testusb.c`
**Purpose:** userspace front-end for kernel usbtest ioctls, with device discovery and optional multithreaded execution across devices. **Important symbols:** local `struct usbtest_param`, `USBTEST_REQUEST`, descriptor scanners `testdev_ifnum()`/`testdev_ffs_ifnum()`, device list `struct testdev`, `handle_testdev()`, CLI parsing in `main()`. **Dependencies/integration:** talks to `/dev/bus/usb/*/*` via `USBDEVFS_IOCTL` and `USBDEVFS_GET_SPEED`, scans devices with `ftw()`, and recognizes known VID/PID pairs including FunctionFS gadgets. **Risks/study notes:** pthread APIs are checked with `< 0` even though they return positive error codes; descriptor matching is heuristic and configuration-agnostic; allocated `testdev` entries are never freed, which is acceptable for a short-lived tool but worth noting.
