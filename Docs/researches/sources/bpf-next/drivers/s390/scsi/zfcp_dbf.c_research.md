# Research: sources/bpf-next/drivers/s390/scsi/zfcp_dbf.c

Source group: `group-003163-b08e97f2bb8b`
Grouped report: `Docs/researches/groups/group-003163-b08e97f2bb8b_research.md`

## `sources/bpf-next/drivers/s390/scsi/zfcp_dbf.c`
- Purpose: implements zfcp debug feature areas and trace-record formatting for HBA/FSF, SAN, SCSI, recovery, and payload dumps.
- Important symbols/configuration: module params `dbfsize` and `dbflevel`; per-adapter `struct zfcp_dbf`; helpers like `zfcp_dbf_hba_fsf_res()`, `zfcp_dbf_san_req()/res()`, `zfcp_dbf_scsi_common()`, and `zfcp_dbf_rec_trig()`.
- Dependencies: uses s390 debug infrastructure (`debug_register`, `debug_event`, views/levels), zfcp request/QTCB structures, scatterlists, FC CT payload structures, and adapter state from other zfcp units.
- Integration role: observability layer for diagnosing firmware responses, SAN traffic, recovery actions, and SCSI failures without changing fast-path logic.
- Risks: payload tracing carefully caps and fragments records, but depends on correct length calculations from firmware/QDIO metadata; many trace helpers copy raw protocol payloads, so malformed lengths would be dangerous if upstream validation is weak.
- Study notes: `zfcp_dbf_san_res_cap_len_if_gpn_ft()` is a specialized safeguard to avoid dumping oversized name-server `GPN_FT` responses past the last valid entry, showing that debug ABI volume is actively managed.
