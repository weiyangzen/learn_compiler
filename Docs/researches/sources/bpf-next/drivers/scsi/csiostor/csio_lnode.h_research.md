# Research: sources/bpf-next/drivers/scsi/csiostor/csio_lnode.h

Source group: `group-003192-aa7224b90955`
Grouped report: `Docs/researches/groups/group-003192-aa7224b90955_research.md`

## `sources/bpf-next/drivers/scsi/csiostor/csio_lnode.h`
- Purpose: declares local-node structures, flags, stats, notifications, and public APIs used by the rest of the driver.
- Important symbols/config: limits `CSIO_FCOE_MAX_NPIV`, `CSIO_FCOE_MAX_RNODES`; feature flags `CSIO_LNF_*`; transport event enum `csio_ln_fc_evt`; `struct csio_fcf_info`; `struct csio_service_parms`; main `struct csio_lnode`; notification enum `csio_ln_notify`.
- Dependencies: `linux/kref.h`, `linux/workqueue.h`, FC ELS types, and `csio_hw.h`.
- Integration role: provides the shared model for physical and NPIV lnodes, including FC identifiers, child lists, rnode list head, per-lnode stats, FDMI request storage, and FC transport-facing state.
- Risks: `struct csio_lnode` is large and multi-role; root, physical, and NPIV lnodes share one struct with behavior distinguished by pointer relationships and flags, so invariants are convention-based. Reference-counted sharing of `fcfinfo` across parent/child lnodes is important.
- Study notes: this header is best read after `csio_lnode.c`; otherwise many fields such as `fcfinfo`, `mgmt_req`, and `cln_head` are only meaningful once state transitions are understood.
