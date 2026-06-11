# Research: sources/bpf-next/include/scsi/scsi_common.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/scsi_common.h`
Purpose: utilities shared by initiator and target code for command sizing, persistent reservation type mapping, LUN conversions, and normalized sense handling. Important symbols are `scsi_varlen_cdb_length()`, `COMMAND_SIZE()`, `scsi_command_size()`, `scsi_command_control()`, `struct scsi_sense_hdr`, `scsi_sense_valid()`, and sense construction/parsing prototypes. Dependencies are SCSI protocol constants and generic types. Integration role: common parsing/helpers layer used broadly across the stack. Risks/study notes: command size logic special-cases `VARIABLE_LENGTH_CMD`; sense normalization/build helpers are key for error handling and passthrough code; `scsi_sense_hdr` is a normalized overlay, not the original sense buffer.
