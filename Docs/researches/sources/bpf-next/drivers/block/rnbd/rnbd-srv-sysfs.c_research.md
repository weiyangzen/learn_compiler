# Research: sources/bpf-next/drivers/block/rnbd/rnbd-srv-sysfs.c

Source group: `group-001068-3038a56cf114`
Grouped report: `Docs/researches/groups/group-001068-3038a56cf114_research.md`

## `sources/bpf-next/drivers/block/rnbd/rnbd-srv-sysfs.c`
Purpose: server-side sysfs exposure for exported backing devices and per-session mappings.

Important symbols/configuration:
- Creates `/sys/class/rnbd-server/ctl/devices`.
- Per exported backing device kobject under `devices/<bdev>`, with nested `sessions/<sessname>`.
- Per-session attributes: `read_only`, `access_mode`, `mapping_path`, writable `force_close`.

Dependencies:
- Linux kobject/sysfs/class/device APIs.
- Server runtime types from `rnbd-srv.h`.
- `rnbd_srv_sess_dev_force_close()` and `rnbd_destroy_sess_dev()` from server core.

Integration role:
- Observability and administrative force-close surface for active exports.
- `force_close` removes the session-device sysfs object, which triggers release-driven cleanup.

Risks:
- Sysfs object destruction is tied to kobject release callbacks; force-close uses `sysfs_remove_file_self()` to avoid self-deadlock, so lifecycle reasoning matters.
- `rnbd_srv_dev_release()` and `rnbd_srv_sess_dev_release()` free objects on final kobject put, not immediately at control action time.

Study notes:
- Device sysfs is created lazily only after a backing block device has been successfully opened.
- Device session directories are named by RTRS session name, not by RNBD `device_id`.
