# Research: sources/bpf-next/drivers/s390/scsi/zfcp_qdio.h

Source group: `group-003164-557cc8d97ce5`
Grouped report: `Docs/researches/groups/group-003164-557cc8d97ce5_research.md`

## `sources/bpf-next/drivers/s390/scsi/zfcp_qdio.h`
- Purpose: defines the QDIO runtime structures and the inline helper API for initializing, filling, limiting, chaining, and accounting request SBALs.
- Important symbols/configuration: `ZFCP_QDIO_MAX_SBALS_PER_REQ == 36` is the main upper bound for chained requests; `struct zfcp_qdio` holds queue memory, free-count state, locks, tasklets, timer, and queue capability limits; `struct zfcp_qdio_req` tracks per-request SBAL state.
- Dependencies: uses `<asm/qdio.h>` and interrupt infrastructure; included by `zfcp_def.h` and implemented against by `zfcp_qdio.c`.
- Integration role: these helpers are used throughout `zfcp_fsf.c` to map QTCBs and scatterlists into QDIO buffer elements, especially `zfcp_qdio_req_init()`, `zfcp_qdio_fill_next()`, `zfcp_qdio_set_sbale_last()`, `zfcp_qdio_sbals_from_sg()`, and the multibuffer helpers.
- Risks: the helpers encode subtle invariants, for example `zfcp_qdio_fill_next()` is only valid for single-SBAL requests, `zfcp_qdio_set_data_div()` writes into SBALE 0 metadata, and `sbal_limit` depends on the instantaneous `req_q_free` snapshot taken during request setup.
- Study notes: this header is the right place to understand the request memory layout before reading higher-level FSF send paths; the `req_id` in SBALE 0 and chained data segments after it explain how completion-side request lookup works.
