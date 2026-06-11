# Research: sources/bpf-next/include/trace/events/target.h

Source group: `group-003859-89e195dde62e`
Grouped report: `Docs/researches/groups/group-003859-89e195dde62e_research.md`

## `sources/bpf-next/include/trace/events/target.h`
- Purpose: traces SCSI target-core command sequencing and completion from the target side.
- Important symbols/configuration: large symbolic decoders for SCSI opcodes, SAM task attributes, and SCSI status; `target_sequencer_start` and `target_cmd_complete` capture LUN, tag, opcode, CDB, data length, control byte, initiator name, and on check condition up to 18 bytes of sense data.
- Dependencies/integration/risk/study notes: depends on target-core `se_cmd` and SCSI protocol helpers. It is effectively a mirror of initiator-side SCSI observability but focused on target execution/results, making it useful for end-to-end command correlation.
