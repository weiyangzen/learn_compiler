# Research: sources/bcc/src/cc/bcc_proc.h

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/src/cc/bcc_proc.h`
Public declarations for process/module/kernel-symbol helpers used by symbolization and probe attachment logic. It defines `mod_info`, module/kernel-symbol callback types, shared-library/executable lookup APIs, module iteration, kernel-symbol iteration, and process-language detection. Integration role is the C-facing contract for the process-introspection logic in `bcc_proc.c`.
