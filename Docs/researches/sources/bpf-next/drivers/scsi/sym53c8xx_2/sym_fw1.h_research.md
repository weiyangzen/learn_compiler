# Research: sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_fw1.h

Source group: `group-003281-94c49fdd3b8f`
Grouped report: `Docs/researches/groups/group-003281-94c49fdd3b8f_research.md`

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_fw1.h`
Purpose: first-generation SYM SCRIPTS firmware template, expressed as C structs plus initialized opcode arrays for script sections A, B, and Z.

Important symbols/configuration: `struct SYM_FWA_SCR`, `SYM_FWB_SCR`, and `SYM_FWZ_SCR` define fixed layout and label offsets for the executable/data regions. Many section lengths are conditional on `SYM_CONF_*` and optional target-role/IARB support. Script labels such as `start`, `dispatch`, `reselected`, `data_in`, `msg_in_etc`, and `data_ovrun` are the named entry points later exported via offsets.

Dependencies/integration: consumes the SCRIPTS DSL from `sym_defs.h` and relocation helpers from `sym_fw.h`. `sym_fw.c` includes this header multiple times under macro rebinding to derive offset tables and firmware descriptors, then fills the variable SG-transfer regions at runtime.

Behavior notes: script A handles scheduling, selection, phase dispatch, disconnect/reselect, and PM mini-scripts; script B handles negotiation, message processing, abort paths, overruns, and auxiliary data slots; script Z provides a small initialization/snoop test program. Numerous comments document intended controller behavior and coordination with C-side interrupt/error handling.

Risks: this is effectively handwritten microcode in C initializers. Structural lengths must stay synchronized with content; the header explicitly warns that edits require length updates. Self-modifying script areas (`_sms_*`) and data placeholders (`SCR_DATA_ZERO`) make maintenance error-prone.

Study notes: treat this as firmware source, not ordinary C logic. Start with the section-struct declarations to understand label boundaries, then read the initialized arrays as a state machine: scheduler/select path, phase dispatch, completion/disconnect, reselection, then helper/message scripts.
