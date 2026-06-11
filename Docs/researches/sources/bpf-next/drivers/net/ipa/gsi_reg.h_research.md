# Research: sources/bpf-next/drivers/net/ipa/gsi_reg.h

Source group: `group-002684-a127a9f383eb`
Grouped report: `Docs/researches/groups/group-002684-a127a9f383eb_research.md`

## `sources/bpf-next/drivers/net/ipa/gsi_reg.h`
- Purpose: Register-ID catalog plus field/opcode/interrupt enums for GSI register encoding and decoding.
- Important symbols/configuration: `enum gsi_reg_id`, per-register field enums, command opcodes (`gsi_ch_cmd_opcode`, `gsi_evt_cmd_opcode`, `gsi_generic_cmd_opcode`), IRQ bit enums, error/result enums, and extern declarations for versioned register tables.
- Dependencies/integration: Used together with the generic `reg.h` helpers (`reg_encode`, `reg_decode`, `reg_offset`, `reg_n_offset`) throughout `gsi.c`; `gsi_reg.c` uses the same IDs for validation and version dispatch.
- Risks: Field availability is version-dependent and documented only in comments/enums; misuse of a field on the wrong version would silently produce bad register values unless guarded elsewhere.
- Study notes: This file is the semantic map for MMIO code; understanding the opcode/field enums makes the opaque `reg_encode()` calls in `gsi.c` readable.
