# Research: sources/bpf-next/drivers/block/rnbd/rnbd-clt-sysfs.c

Source group: `group-001068-3038a56cf114`
Grouped report: `Docs/researches/groups/group-001068-3038a56cf114_research.md`

## `sources/bpf-next/drivers/block/rnbd/rnbd-clt-sysfs.c`
Purpose: client-side sysfs control plane for RNBD mapping/unmapping/remapping/resizing and per-device status exposure. It creates `/sys/class/rnbd-client/ctl` plus per-disk `rnbd` kobjects and `/sys/class/rnbd-client/ctl/devices/*` symlinks.

Important symbols/configuration:
- `rnbd_clt_parse_map_options()` parses `map_device` arguments: `sessname`, `path`, `device_path`, optional `dest_port`, `access_mode`, `nr_poll_queues`.
- Mandatory options are enforced via `rnbd_opt_mandatory[]`: `device_path` and `sessname`; `path` is only needed indirectly when a new session must be created.
- Per-device attributes: `state`, `nr_poll_queues`, `mapping_path`, `access_mode`, `session`, plus writable `unmap_device`, `resize`, `remap_device`.
- Top-level writable `map_device` entry maps a remote device and then wires sysfs/kobject state.

Dependencies:
- Linux kobject/sysfs/device/class APIs.
- RTRS address parsing via `rtrs_addr_to_sockaddr()`.
- Core client operations in `rnbd-clt.c`: `rnbd_clt_map_device`, `rnbd_clt_unmap_device`, `rnbd_clt_remap_device`, `rnbd_clt_resize_disk`.

Integration role:
- User entry point for lifecycle management.
- Bridges text sysfs commands into structured RNBD session/device creation and teardown.
- Handles symlink naming by normalizing `pathname` into `pathname@sessname`.

Risks:
- Fixed `paths[6]` limit in `map_device_store()` caps multipath fanout.
- Mandatory-mask logic only requires `device_path` and `sessname`; missing `path` is allowed and later handled by session lookup/creation logic.
- `unmap_device_store()` explicitly warns that device may vanish after unmap; callers must not touch `dev` afterward.
- Sysfs removal races are handled defensively with module refs and `sysfs_remove_file_self`, but this area is concurrency-sensitive.

Study notes:
- `state_show()` intentionally emits legacy strings `"open"`/`"closed"` for mapped/disconnected states due to CLI compatibility.
- `rnbd_clt_add_dev_kobj()` nests the `rnbd` kobject under the block disk device, not under the class control node.
- `destroy_sysfs_files()` explicitly removes the default group before destroying the class device.
