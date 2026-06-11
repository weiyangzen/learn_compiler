# Research: sources/bcc/src/cc/bcc_elf.h

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/src/cc/bcc_elf.h`
Public C header for ELF helpers. It exposes USDT enumeration, load-section iteration, eager/lazy symbol iteration, vDSO symbol iteration, ELF classification helpers, build-id lookup, symbol-string lookup, and `bcc_free_memory()`. Integration role is as the low-level binary-introspection API consumed by symbolization, USDT support, and potentially external callers.
