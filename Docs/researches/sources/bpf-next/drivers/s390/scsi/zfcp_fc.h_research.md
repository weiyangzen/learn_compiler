# Research: sources/bpf-next/drivers/s390/scsi/zfcp_fc.h

Source group: `group-003164-557cc8d97ce5`
Grouped report: `Docs/researches/groups/group-003164-557cc8d97ce5_research.md`

## `sources/bpf-next/drivers/s390/scsi/zfcp_fc.h`
- Purpose: defines FC-side request containers, WKA-port structures, sizing constants for CT/GPN_FT operations, and a few inline helpers for FCP command/response translation.
- Important symbols/configuration: `ZFCP_FC_CT_SIZE_PAGE`, `ZFCP_FC_GPN_FT_*`, and `ZFCP_FC_CTELS_TMO` size the nameserver exchanges; `struct zfcp_fc_req` is the all-in-one storage object reused for ADISC, GID_PN, GPN_FT, GSPN, and RSPN.
- Dependencies: uses FC ELS/FCP/NS wire types and `zfcp_fsf.h`; consumed heavily by `zfcp_fc.c` and indirectly by `zfcp_fsf.c`.
- Integration role: the inline helpers bridge SCSI/FCP semantics into wire-format IUs: `zfcp_fc_scsi_to_fcp()` builds an FCP command from a `scsi_cmnd`, `zfcp_fc_fcp_tm()` builds task-management commands, and `zfcp_fc_eval_fcp_rsp()` maps FCP response state back into SCSI result/sense/residual fields.
- Risks: `zfcp_fc_eval_fcp_rsp()` assumes the in-memory response buffer layout exactly matches `struct fcp_resp_with_ext` plus optional extension blocks; residual-underflow handling can convert a nominally good target status into `DID_ERROR` when Linux underflow expectations are violated.
- Study notes: this header complements `zfcp_fsf.h`: `zfcp_fsf.h` describes the adapter-facing QTCB, while this file describes higher-level FC protocol payloads that get embedded into those requests.
