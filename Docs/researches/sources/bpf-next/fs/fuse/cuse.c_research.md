# Research: sources/bpf-next/fs/fuse/cuse.c

Source group: `group-003585-c4b01aee67b0`
Grouped report: `Docs/researches/groups/group-003585-c4b01aee67b0_research.md`

## `sources/bpf-next/fs/fuse/cuse.c`
- **Purpose:** Implements CUSE, allowing userland to present character devices through FUSE-like request handling.
- **Important symbols:** `struct cuse_conn` combines `fuse_conn`, dummy `fuse_mount`, `cdev`, and `device`; frontend file ops (`cuse_open`, `cuse_read_iter`, `cuse_write_iter`, `cuse_file_ioctl`) proxy device operations into FUSE; `cuse_parse_devinfo` parses init reply metadata; `cuse_process_init_reply` registers chrdev/devfs objects; `cuse_channel_open` starts a new CUSE server session on `/dev/cuse`.
- **Dependencies/config:** Uses standard char-device infrastructure, miscdevice `/dev/cuse`, class/sysfs attributes, FUSE device backend (`fuse_dev_*`), and the CUSE init protocol.
- **Integration role:** Reuses core FUSE request transport to back character devices instead of mounted filesystems.
- **Risks:** Device lifetime is tied to the open “channel”; init reply parsing mutates packed strings and requires a valid `DEVNAME`; uniqueness checks for device names are manual under `cuse_lock`.
- **Study notes:** The top-of-file overview is valuable: “channel” is the FUSE server connection, and closing it triggers full device teardown.
