# Research: sources/bpf-next/net/bluetooth/hidp/sock.c

Source group: `group-004033-743e287887f6`
Grouped report: `Docs/researches/groups/group-004033-743e287887f6_research.md`

## `sources/bpf-next/net/bluetooth/hidp/sock.c`
This file provides the HIDP control socket family and ioctl entry points that userspace uses to add/remove/query HIDP sessions.

- Purpose: register `BTPROTO_HIDP`, implement raw Bluetooth socket creation, and marshal ioctl requests into `hidp_connection_*` helpers.
- Important symbols:
  - Socket lifecycle: `hidp_sock_create`, `hidp_sock_release`, `hidp_sock_ops`, `hidp_proto`, `hidp_sock_family_ops`.
  - Ioctl handling: `do_hidp_sock_ioctl`, `hidp_sock_ioctl`, `hidp_sock_compat_ioctl`.
  - Module/socket setup: `hidp_init_sockets`, `hidp_cleanup_sockets`.
- Dependencies/config:
  - Uses Bluetooth socket infrastructure (`bt_sock_*`, `bt_procfs_*`, `bt_sock_register`) and file-descriptor lookup for caller-supplied L2CAP sockets.
  - `CONFIG_COMPAT` path defines a 32-bit compatible `HIDPCONNADD` translation and special `HIDPGETCONNLIST` handling.
- Integration role: this is the userspace control-plane boundary. Actual protocol work is delegated to `core.c`.
- Risks:
  - Security depends mainly on `CAP_NET_ADMIN` checks for add/delete ioctls.
  - Compat handling is ABI-sensitive; pointer conversion and struct layout must remain exact.
  - The socket itself is mostly ioctl-only; most normal socket ops are intentionally unsupported.
- Study notes:
  - Read this as API plumbing, not data-plane logic.
  - The main flow is fd lookup -> validate/copy request -> call `hidp_connection_add/del/get*` -> copy results back.
