# Research: sources/bpf-next/drivers/block/rnbd/rnbd-log.h

Source group: `group-001068-3038a56cf114`
Grouped report: `Docs/researches/groups/group-001068-3038a56cf114_research.md`

## `sources/bpf-next/drivers/block/rnbd/rnbd-log.h`
Purpose: logging macros for RNBD client and server objects with standardized `<pathname@sessname>` prefixes.

Important symbols/configuration:
- `rnbd_clt_log` / `rnbd_srv_log` helper macros.
- Severity wrappers: `rnbd_*_err`, `_err_rl`, `_info`, `_info_rl`.

Dependencies:
- Includes both client and server headers, so it depends on both object models being visible.

Integration role:
- Uniform diagnostic formatting across control path and data path.
- Rate-limited forms are used in hot/error-prone I/O paths.

Risks:
- Header mutual inclusion is delicate: this file includes `rnbd-clt.h` and `rnbd-srv.h`, while those include `rnbd-log.h` transitively through other paths; build currently relies on include guards/order.
- Macros assume `dev->pathname` and `dev->sess->sessname` exist for both client and server session-device types.

Study notes:
- Server log format includes a colon after the prefix; client format does not.
