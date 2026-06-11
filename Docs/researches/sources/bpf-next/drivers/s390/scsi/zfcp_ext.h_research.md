# Research: sources/bpf-next/drivers/s390/scsi/zfcp_ext.h

Source group: `group-003164-557cc8d97ce5`
Grouped report: `Docs/researches/groups/group-003164-557cc8d97ce5_research.md`

## `sources/bpf-next/drivers/s390/scsi/zfcp_ext.h`
- Purpose: central declaration hub for cross-file functions and globals, effectively the driver’s internal module interface.
- Important symbols/configuration: exports are grouped by implementation unit (`zfcp_aux.c`, `zfcp_erp.c`, `zfcp_fc.c`, `zfcp_fsf.c`, `zfcp_qdio.c`, `zfcp_scsi.c`, `zfcp_sysfs.c`, `zfcp_unit.c`); also exposes shared globals like `zfcp_fc_req_cache`, `zfcp_fsf_qtcb_cache`, and `zfcp_scsi_transport_template`.
- Dependencies: includes `zfcp_def.h` and `zfcp_fc.h`, so it sits above core type definitions and below per-module implementations.
- Integration role: serves as an index of subsystem boundaries and who calls whom; for this subset it makes the layering visible: ERP calls FSF/FC/SCSI helpers, FSF calls ERP/FC/QDIO helpers, FC calls ERP/FSF, and QDIO completion feeds FSF.
- Risks: coupling is high and mostly compile-time/global; there is little abstraction beyond C function boundaries, so behavioral contracts are encoded in comments and call patterns rather than types.
- Study notes: this header is the quickest way to find the implementation file behind an inline call site or trace helper mentioned elsewhere in the subset.
