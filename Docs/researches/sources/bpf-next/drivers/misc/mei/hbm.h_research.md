# Research: sources/bpf-next/drivers/misc/mei/hbm.h

Source group: `group-002307-5e9e799bdfa9`
Grouped report: `Docs/researches/groups/group-002307-5e9e799bdfa9_research.md`

## `sources/bpf-next/drivers/misc/mei/hbm.h`
Purpose: public HBM interface for the MEI core plus the HBM protocol state enum.

Important symbols/configuration:
- `enum mei_hbm_state` defines handshake phases from `MEI_HBM_IDLE` through `MEI_HBM_STARTED`/`STOPPED`.
- Exposes request helpers such as `mei_hbm_start_req()`, `mei_hbm_cl_connect_req()`, `mei_hbm_pg()` and dispatch entry `mei_hbm_dispatch()`.

Dependencies:
- Forward-declares `mei_device`, `mei_msg_hdr`, `mei_cl`.
- Relies on HBM message/status/version definitions living in `hw.h`.

Integration role:
- Small contract layer between core/init/interrupt code and HBM implementation.

Risks:
- Header only declares a subset of HBM internals; many critical flows remain private to `hbm.c`.

Study notes:
- Use this file as the map of externally callable HBM services; the actual protocol details are in `hbm.c` and `hw.h`.
