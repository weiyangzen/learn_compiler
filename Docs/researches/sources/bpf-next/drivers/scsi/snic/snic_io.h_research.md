# Research: sources/bpf-next/drivers/scsi/snic/snic_io.h

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/snic/snic_io.h`
- Purpose: request-buffer and SG-list layout definitions shared by IO/control paths.
- Important symbols/deps: `struct snic_sg_desc`, request-cache types, `struct snic_internal_io_state`, `enum snic_ioreq_state`, `struct snic_req_info`, and pointer-conversion macros `rqi_to_req`, `req_to_rqi`, `req_to_sgl`.
- Risks/study notes: `snic_req_info` alignment is described in comments but not statically asserted; `snic_internal_io_state.rqi` is typed as `char *`, so many call sites cast through macros.
