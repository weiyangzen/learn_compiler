# Research: sources/bpf-next/drivers/scsi/constants.c

Source group: `group-003191-9bb44fbe00ad`
Grouped report: `Docs/researches/groups/group-003191-9bb44fbe00ad_research.md`

## `sources/bpf-next/drivers/scsi/constants.c`
- Purpose: shared SCSI string tables and lookup helpers for opcodes, service actions, sense keys, ASC/ASCQ text, host-byte names, and midlayer return codes.
- Important symbols: `cdb_byte0_names`, the `value_name_pair`/`sa_name_list` tables, `scsi_opcode_sa_name()`, `additional[]` + `additional_text` generated from `sense_codes.h`, `additional2[]` range-based sense descriptions, and exported helpers `scsi_sense_key_string()`, `scsi_extd_sense_format()`, `scsi_hostbyte_string()`, `scsi_mlreturn_string()`.
- Dependencies: core SCSI headers plus local inclusion of `sense_codes.h`.
- Integration role: pure decoding/diagnostic support used across the SCSI stack for logs, error reporting, and debug output.
- Risks: table coverage is only as current as the maintained constants; most lookups are linear scans; `scsi_opcode_sa_name()` can return `true` even when no specific service-action name is found, because opcode support and action-name support are separated.
- Study notes: the compact `additional[]`/`additional_text` layout is the main implementation trick here; it trades lookup speed for much smaller static data.
