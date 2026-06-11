# Research: sources/bpf-next/include/linux/platform_data/cros_ec_chardev.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/platform_data/cros_ec_chardev.h`
Userspace-facing ChromeOS EC character-device ABI header. It defines `CROS_EC_DEV_VERSION`, the `cros_ec_readmem` ioctl payload, and three ioctls: `CROS_EC_DEV_IOCXCMD`, `CROS_EC_DEV_IOCRDMEM`, and `CROS_EC_DEV_IOCEVENTMASK`; it depends on `cros_ec_commands.h` for `struct cros_ec_command` and EC memory-map constants. This is the clearest ABI-sensitive file in the set: structure layout, ioctl numbers, and buffer sizing must remain stable for userspace compatibility.
