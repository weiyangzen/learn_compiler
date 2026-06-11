# Research: sources/bpf-next/drivers/block/rnbd/rnbd-srv.h

Source group: `group-001068-3038a56cf114`
Grouped report: `Docs/researches/groups/group-001068-3038a56cf114_research.md`

## `sources/bpf-next/drivers/block/rnbd/rnbd-srv.h`
Purpose: shared server declarations for runtime and sysfs code.

Important symbols/configuration:
- Structs: `rnbd_srv_session`, `rnbd_srv_dev`, `rnbd_srv_sess_dev`.
- Prototypes for sysfs creation/destruction and `rnbd_destroy_sess_dev()`.

Dependencies:
- RTRS, xarray/idr-like storage, kref, protocol definitions, logging macros.

Integration role:
- Defines the server ownership graph:
  - session owns `index_idr` mapping RNBD device IDs to `rnbd_srv_sess_dev`;
  - `rnbd_srv_dev` tracks shared backing-device state across sessions;
  - `rnbd_srv_sess_dev` binds one session to one backing device/open instance.

Risks:
- `keep_id` and `destroy_comp` make teardown semantics nontrivial.
- `pathname[NAME_MAX]` stores the client-supplied export path, not the fully resolved host path.

Study notes:
- `readonly` is duplicated as a bool even though `access_mode` exists; the server uses both for sysfs and write-count accounting.
