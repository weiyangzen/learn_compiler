# Research: sources/bpf-next/drivers/infiniband/core/iwcm.h

Source group: `group-001966-cf0772dac51c`
Grouped report: `Docs/researches/groups/group-001966-cf0772dac51c_research.md`

## `sources/bpf-next/drivers/infiniband/core/iwcm.h`
- Purpose: private state definitions for iWARP CM.
- Important symbols/configuration: `enum iw_cm_state` lifecycle states; `struct iwcm_id_private` embedding public `iw_cm_id` plus state, flags, `qp`, completion/waitqueue, spinlock, refcount, and preallocated work list.
- Dependencies: public iWARP CM types and provider-owned `ib_qp`.
- Integration role: backing object for every CM ID used by `iwcm.c`.
- Risks: flag values are plain bit numbers (`IWCM_F_DROP_EVENTS`, `IWCM_F_CONNECT_WAIT`) and must remain consistent with bitops usage.
- Study notes: the public `iw_cm_id` is the first field, so most code container-ofs between public and private forms.
