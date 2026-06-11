# Research: sources/bpf-next/tools/include/linux/seq_file.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/linux/seq_file.h`
Purpose: forward declaration shim for seq_file users.

Important symbols/configuration: `struct seq_file;`

Dependencies/integration: avoids dragging kernel seq_file implementation into `tools/`.

Risks/study notes: only enough for pointer/reference declarations.
